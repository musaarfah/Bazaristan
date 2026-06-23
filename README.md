# Bazaristan

> Multi-tenant reseller marketplace with commission tracking, role-based access control, and full order lifecycle management.

Bazaristan is a B2B2C e-commerce platform built around a reseller distribution model. An admin maintains the product catalog, sets cost and selling prices, and configures per-product commission rates. Approved resellers each receive a unique storefront at `/store/{slug}`, curate their own product selection, and share that link to drive sales. Customers order through reseller URLs with no account required — cash on delivery only.

All business rules are enforced at the API layer: stock is reserved at order creation, commission is calculated from a price snapshot stored on the order item so historic records remain stable after pricing changes, and customer PII is AES-256 encrypted at rest and masked in every reseller-facing API response before it leaves the serializer.

---

## Key Features

- **Multi-tenant storefronts** — Each reseller gets a unique slug. `ResellerProductSelection` controls which products appear on their store. A platform store (`mandistan`) serves the full unfiltered catalog.
- **Commission engine** — Per-product commission configured as a fixed amount or a percentage of gross profit. Calculated at order creation from a price snapshot; stored in a `ResellerEarning` ledger with `pending → completed → deducted` lifecycle transitions.
- **Three-role access control** — `super_admin`, `sub_admin`, `reseller` — each enforced by dedicated DRF permission classes on every view. Sub-admins get module-level grants plus fine-grained action flags.
- **Order lifecycle** — Nine-state order machine (`pending → confirmed → processing → shipped → delivered → completed`). Allowed transitions enforced server-side. Full audit trail via immutable `OrderStatusHistory` records.
- **Background email jobs** — All emails dispatched via Celery tasks. A periodic `check_unconfirmed_orders` task runs every 30 minutes and sends reseller reminders at 2 hours and escalation warnings at 6 hours, without duplicate sends.
- **Customer PII protection** — Phone, email, and address AES-256 encrypted at rest. Resellers cannot access any PII by default. Admin enables per-field visibility via `CustomerDataPermission` toggles; masking is enforced in the serializer, not the frontend.
- **Granular sub-admin permissions** — One `SubAdminModulePermission` record per module per sub-admin: a `granted` flag plus action-level flags such as `can_update_status`, `can_view_cost_price`, and `can_manage_cancellations`.
- **Inventory management** — Stock decremented at order creation. Automatically restored on cancellation before shipment. Admin manually controls restoration on returns.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14 (App Router) — separate route groups for `(admin)`, `(reseller)`, and public `store/[slug]` |
| Backend | Django 5 + Django REST Framework — JWT auth, custom permission classes, AES-256 field encryption |
| Database | PostgreSQL |
| Background Jobs | Celery + Redis — email dispatch queue, Celery Beat for periodic order checks |
| Storage | Cloudinary — product and profile images stored as URL + public_id pairs |
| Auth | SimpleJWT — 15-minute access tokens; 7-day refresh token in HTTP-only cookie, never localStorage |
| Deployment | Railway — Django, Next.js, PostgreSQL, Redis, and Celery worker in one project |

---

## System Architecture

Three distinct user roles, each with a separate API surface. No role can access another's endpoints — enforced by permission classes on every view, never by frontend conditionals.

**`super_admin`**
Full platform access. Creates sub-admins and configures their module permissions. Manages reseller approvals, category and product access grants, and controls customer PII visibility per reseller via `CustomerDataPermission` toggles.

**`sub_admin`**
Access restricted to modules explicitly granted by super_admin. Each `SubAdminModulePermission` record covers one module (products, orders, resellers, analytics) with a `granted` flag plus fine-grained action flags checked by individual views.

**`reseller`**
Dashboard, own orders, earnings ledger, and store link only. Cannot create or price products. Order confirmation is gated behind a `can_confirm_orders` flag on the reseller's `ResellerProfile`, set explicitly by admin.

### Order Status Machine

```
pending → confirmed → processing → shipped → delivered → completed
```

Branch statuses: `cancelled` (from pending only) · `failed_delivery` (from shipped) · `returned` (from delivered or failed_delivery). Transitions enforced server-side via an explicit allowlist — no backwards movement.

---

## Technical Highlights

**Commission calculation with price snapshots**
Commission is computed at order creation, not at delivery. Each `OrderItem` stores a snapshot of `unit_selling_price`, `unit_cost_price`, `commission_type`, and `commission_value` at the moment of purchase — so the admin can reprice any product without retroactively altering historic commission records.

```python
def _calculate_item_commission(qty, selling, cost, commission_type, commission_value):
    gross_profit = selling - cost
    if commission_type == "fixed":
        amount = commission_value * qty
    else:  # percentage of gross profit
        amount = (gross_profit * commission_value / Decimal("100")) * qty
    return max(amount, Decimal("0"))  # clamp — never negative
```

**Idempotent Celery Beat email reminders**
`check_unconfirmed_orders` runs every 30 minutes via Celery Beat. Rather than dispatching on every tick, it checks `reminder_sent_at` and `warning_sent_at` timestamps stored on the `Order` model — a 2-hour threshold triggers `send_reseller_order_reminder`, a 6-hour threshold triggers `send_reseller_order_warning`. The timestamp check prevents duplicate sends even if the Beat schedule drifts.

**Single view, two storefront surfaces**
`PublicStoreView` resolves the incoming slug at request time. If the slug matches `settings.PLATFORM_STORE_SLUG` (`"mandistan"`), it returns all active products. Otherwise it looks up the `ResellerProfile` by slug and returns only the reseller's `ResellerProductSelection`. The Next.js frontend mirrors this with two route groups — `store/(platform)/` and `store/[slug]/` — that share the same `StoreView` component, parameterised by slug and URL base path.

**Two-layer sub-admin permission model**
The `SubAdminModulePermission` DRF permission class checks module-level access on every request. Individual views then call `get_subadmin_flag(user, module, flag)` to check action-level flags such as `can_update_status`, `can_view_customer_pii`, or `can_view_cost_price`. Super admins bypass all checks — the helper always returns `True` for them — so view logic stays clean without branching on role in every handler.

---

*Source code is private (client project). Available for walkthrough during interviews.*
