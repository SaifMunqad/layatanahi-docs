# Protected Privacy Mode & Offline Systems

*Understand how Layatanahi protects business operational data across Cloud, Protected Privacy Mode, and Pure Offline deployments.*

---

## Why Does a Business Branch Show as "Protected"?

When you visit a business branch profile or select a supplier on Layatanahi and see a **Protected Business Branch** notice, that business has enabled **Protected Privacy Mode** (`is_privacy_mode`).

In Protected Privacy Mode, Layatanahi stores **only minimal business and branch identity** (`business`, `branch`, and authorized employee memberships) so the business can verify its identity and exchange **Business-to-Business (B2B) Sale and Payment Requests** when connected to the internet.

All day-to-day operational data remains **100% off Layatanahi's cloud servers** and is stored exclusively on the business's own hardware:
- Product stock quantities, warehouse batches, and pricing
- Retail point-of-sale (POS) receipts and local purchases
- Customer and local supplier directories
- Cash drawer and bank account balances, incomes, and expenses
- Employee personal HR files, guarantors, and salary slips

---

## How Layatanahi's Three System Plans Compare

| Capability | 1. Full Cloud System | 2. Protected Privacy Mode | 3. Pure Offline Mode |
| :--- | :--- | :--- | :--- |
| **Operational Database Location** | Layatanahi Cloud | Owner's Phone (SQLite) **or** Local LAN Server (MySQL / PostgreSQL) | Owner's Phone (SQLite) **or** Local LAN Server (MySQL / PostgreSQL) |
| **Public Storefront & Live Stock** | Enabled | **Protected (Hidden)** | Disabled |
| **Customer & B2B Orders (`orders`)** | Enabled | **Disabled** | Disabled |
| **B2B Sale & Payment Requests** | Enabled | **Enabled (When Online)** | Disabled |
| **Global Product Catalog Updates** | Live Cloud | **Automatic Delta Updates When Online** | Bundled Offline Seed & App Upgrades |
| **3D Models, Online Gateways, Delivery & Cloud AI** | Enabled | Disabled | Disabled |
| **Subscription Requirement** | Active Subscription | Checked Only on Online B2B Mutations | **Free Forever** |

---

## How to Trade With a Protected Business Branch

Because Protected Branches do not publish live cloud stock or accept asynchronous **Purchase Orders**, Purchase Order creation targeting a Protected Branch is disabled.

To trade B2B with a Protected Branch:
1. **Coordinate directly** with the branch manager or sales representative.
2. **Send or receive a B2B Sale Request** (`Sale → Normal Sell → Branch Receiver`):
   - When an **Online Seller** sends a B2B Sale Request, the Protected Buyer reviews and accepts it when online, recording the received stock into their own private local database.
   - When a **Protected Seller** sends a B2B Sale Request while online, the B2B invoice and request are registered for counterparty acceptance while a copy is saved directly to the Protected Seller's local database.
3. **Settle via Payment Verification Requests** once both parties confirm payment terms.

---

## Single-Phone vs. Multi-User Local Network (LAN) Hosting

Businesses using **Protected Privacy Mode** or **Pure Offline Mode** can choose the database topology that fits their team size during onboarding:
- **Single-User Phone Mode**: Runs the operational system and embedded SQLite database directly inside the owner's phone—zero external server required.
- **Multi-User LAN Server Mode**: Runs a hardened, feature-stripped Layatanahi LAN Server with **MySQL or PostgreSQL** on a local network computer (binding the database strictly to `127.0.0.1`, enforcing TLS certificate pinning and per-employee RBAC), managed directly from the Business Owner's phone.
