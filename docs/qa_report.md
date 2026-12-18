# QA Report — Dynasty Eat & Greet Website Demonstration

**Scope:** The 5 interactive screens (`Home`, `Menu`, `Product Details`, `Cart & Checkout`, `About, Gallery & Contact`) across `mobile` (390px) and `laptop` (1280px) viewports. The component kit files referenced by the design-system document are not included in this project package.

---

## 1. Automated Layout, Token & Contrast Verification (`design-checker`)

| Target | Viewports | Code Errors | Rendered Errors | Status |
| :--- | :--- | :--- | :--- | :--- |
| `screens/` (5 files, Run 1) | `mobile`, `laptop` | 0 | 1 (`text-token-size-consistency` on `AboutGalleryContact.html`) | Fixed |
| `screens/` (5 files, Run 2) | `mobile`, `laptop` | 0 | 0 | **PASS** |

---

## 2. Functional & Interactive Checklist

- **Navigation & Responsive Layout:** Sticky header with desktop links and mobile hamburger drawer (`Home`, `Menu`, `Platters & Deals`, `Cart & Checkout`, `About & Contact`) verified across 390px and 1280px viewports.
- **149-Item Menu & Filtering:** All 149 verified Foori.pk dishes across 22 categories render in `Menu.html` with live category tabs, keyword search, sorting (`Category Order`, `Price Low–High`, `Price High–Low`, `Name A–Z`), and empty-state reset.
- **Product Quick View & Details:** Quick View modal on `Menu.html` and dedicated `ProductDetails.html` support quantity adjustment and add-to-cart.
- **Cart Persistence:** Cart state persists in `localStorage` (`dynasty_daska_cart_v1`) wrapped in `try/catch` for sandboxed `srcdoc` compatibility, with in-memory fallback. A new cart starts empty.
- **WhatsApp Ordering (`+92 344 4900136`):** Generates a URL-encoded `wa.me/923444900136?text=...` link with Delivery/Pickup mode, itemized quantities, and PKR total; requires explicit user click and never sends automatically.
- **Simulated Checkout:** Validates required Name, Phone, and conditional Delivery Address fields before displaying a local demonstration receipt (`#DYN-XXXX`); transmits no data and processes no payments.
- **Images:** No local image files are included in the ZIP. Pages reference externally hosted `lh3.googleusercontent.com` images, so rendering depends on that host; image availability was not verified as part of this package check.
