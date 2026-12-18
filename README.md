# KartBazaar — Fashion E-commerce UI/UX Concept 🇮🇳

> **Concept work, clearly labelled.** KartBazaar is a *fictional* fashion e-commerce
> brand invented for this portfolio project. It is not a real store, client, or
> employer, and no real products are sold or payments processed. All ratings,
> pin-code counts, and prices are illustrative design copy in ₹ (INR).

A mobile-first, editorial fashion storefront for India — designed and built by
**Mohit Panchariya** as a UI/UX portfolio piece. One single `index.html` file,
zero external dependencies (no CDN, no web fonts, no stock images — product
visuals are CSS gradients + inline SVG), with a fully working shop → bag →
checkout flow in vanilla JavaScript.

**Live demo:** open `index.html` in any browser. No build step, no server.

---

## 1. The problem

Indian fashion shoppers — especially outside the metros — abandon carts for
predictable reasons:

1. **Price anxiety.** MRP vs. selling price is unclear, shipping appears only
   at the last step, and totals jump at checkout.
2. **Fit anxiety.** Size selection is buried, sold-out sizes look selectable,
   and return policies hide in footers.
3. **Payment friction.** UPI and Cash on Delivery (COD) are how most of India
   actually pays, yet many checkouts lead with cards.
4. **Trust gaps.** First-time shoppers look for delivery time, COD, and
   returns *before* they look at the size chart.

**Design goal:** a storefront where price, fit, delivery, and payment answers
are visible at the moment each question occurs — and where the free-shipping
threshold actively (but honestly) nudges basket size.

## 2. Research assumptions

This is a concept project, so assumptions are stated explicitly instead of
dressed up as findings:

| Assumption | Design response |
|---|---|
| Most traffic is mobile, often mid-range Android | Mobile-first layout, 2-column grid, bottom-sheet modals, large tap targets (≥44px) |
| Shoppers compare in ₹ and think in discounts | Every card shows price + struck-through MRP + "% off"; sort includes *Biggest Discount* |
| Free-shipping thresholds drive basket building | Live progress bar in the bag: "Add ₹X more for FREE shipping" (threshold ₹999) |
| UPI first, COD second, cards third | Payment step ordered UPI → Card → COD, with a UPI-at-delivery tip on COD |
| PIN code = delivery confidence | 6-digit PIN + 10-digit mobile validation with friendly, specific error messages |
| Festive/ethnic + everyday western mix | Catalogue blends kurtis, Nehru jackets, juttis with sneakers, linen, denim |
| Data-light browsing | Zero external requests; gradient/SVG visuals instead of product photography |

## 3. User flow

```
Land (hero: "Desi heart. Global style.")
  │
  ├─ Filter by category (All / Women / Men / Footwear / Accessories)
  ├─ Search ("kurti", "sneakers"…)  ·  Sort (price ↑↓, rating, discount)
  │
  ▼
Product card ──♡ wishlist toggle
  │  tap
  ▼
Product detail (bottom sheet on mobile / dialog on desktop)
  ├─ Size selector (sold-out sizes disabled + struck through)
  ├─ Quantity stepper (1–5)
  ├─ Price, MRP, % off, EMI hint, delivery / returns / COD perks
  └─ Add to Bag ── size required, with inline error if skipped
  │
  ▼
Bag drawer (slides in from right)
  ├─ Free-shipping progress bar (₹999 threshold)
  ├─ Quantity +/−, remove per line, per-size line items
  └─ Subtotal, savings vs MRP, shipping, grand total
  │
  ▼
Checkout — Step 1: Address (name, mobile, PIN, city, address; validated)
         — Step 2: Payment (UPI ID / Card with auto-formatting / COD)
         — Step 3: Placed ✓ (order ID, ETA, amount, tracking note)
```

Quick-add from a card respects the same rules: one-size products go straight
to the bag; sized products open the detail view so a size is never guessed.

## 4. Screens

1. **Storefront / Hero** — editorial serif headline, layered gradient
   look-cards with price tags, trust strip (delivery, COD, returns, secure
   payments), and a persistent "Concept Project" badge in the header.
2. **Shop grid** — 12 fictional products across 4 categories; category pills
   with counts, live search, 5 sort modes, wishlist hearts, colour dots,
   rating + review counts, and an honest empty state with "Clear filters".
3. **Product detail** — large gradient visual, size selector with sold-out
   states, quantity stepper, wishlist, and a 2×2 perks grid answering
   delivery/returns/COD/quality questions inline.
4. **Bag drawer** — free-shipping progress bar, line items keyed by
   product + size, quantity controls, remove, savings-vs-MRP line, totals.
5. **Checkout (3 steps)** — progress indicator (Address → Payment → Placed),
   validated Indian address form, UPI/card/COD payment options with
   method-specific fields, order summary on every step, back navigation
   without losing typed data.
6. **Order placed** — success state with generated order ID (e.g. `KB482913`),
   delivery estimate (+4 days), payment-specific instructions, and a clear
   "concept checkout" disclaimer.

## 5. Key design decisions

- **Editorial, not app-like.** Fashion sells aspiration, so the design borrows
  from magazine layouts — oversized serif headlines, italic accents, highlight
  strokes — rather than the dense utility UI of fintech/health apps.
- **Warm coral/amber + charcoal.** Coral `#FF5A3C` reads festive and Indian
  (marigold, sindoor, sunset) without copying any real retailer's palette;
  charcoal keeps it premium and anchors text contrast.
- **Honest pricing everywhere.** MRP, discount %, savings, and shipping are
  shown before checkout — the total never surprises.
- **The progress bar does the upselling.** Instead of popups, the bag shows
  exactly how far the shopper is from free shipping.
- **Errors that help.** Validation names what's missing ("Please add a valid
  10-digit mobile number") and highlights the exact fields.
- **No fake urgency.** No countdown timers or invented "only 2 left" claims —
  sold-out sizes are the only scarcity shown, and they're real states in the UI.
- **Concept honesty.** "Concept Project" badge, footer disclaimer, and
  checkout microcopy make it impossible to mistake this for a real store.

## 6. Design system

### Colour

| Token | Hex | Use |
|---|---|---|
| `--coral` | `#FF5A3C` | Primary accent, CTAs, badges, active states |
| `--coral-dark` | `#E04424` | Hover states, eyebrow labels |
| `--amber` | `#FFB020` | Highlights, stars, gradient partner |
| `--amber-soft` | `#FFF3D6` | Concept badge, tips, order chip |
| `--charcoal` | `#1E1B18` | Headlines, header/footer, primary buttons |
| `--ink` | `#2B2521` | Body text |
| `--muted` | `#7A6F66` | Secondary text |
| `--cream` | `#FFF9F2` | Page background |
| `--sand` | `#F7EDE1` | Secondary buttons, fills |
| `--line` | `#EFE6DC` | Borders, dividers |
| `--green` | `#178A50` | Discounts, free shipping, success |

Product visuals use per-product 155° gradients (e.g. Banarasi kurti:
`#FF8A5C → #E04424 → #B92E4A`) with white inline-SVG garment silhouettes —
no photography needed, and the whole page works offline.

### Typography

- **Display:** Georgia (system serif) — editorial headlines, prices in hero,
  section titles. Italic + coral for accent words.
- **UI/body:** System sans stack (`-apple-system, "Segoe UI", Roboto…`) —
  zero web-font downloads, native feel on Android and iOS.
- **Scale:** Hero `clamp(2.5rem, 8vw, 4.6rem)` · H2 `clamp(1.8rem, 5vw, 2.6rem)`
  · body `1rem/1.55` · eyebrow labels `0.72rem`, uppercase, `0.16em` tracking.

### Components

Announcement bar · sticky glass header with cart/wishlist badges · category
pills · search + sort toolbar · product card (visual, badge, wishlist, rating,
price block, colour dots, add button) · bottom-sheet/dialog modal · size
selector chips · quantity stepper · slide-in bag drawer · free-shipping
progress bar · 3-step checkout indicator · payment option radio cards ·
toast notifications · empty states · editorial banner · footer.

### Layout & motion

- Mobile-first; grid 2 → 3 → 4 columns at 720px / 1024px.
- Radius: 18px cards, 26px modals, pill buttons.
- Motion: drawer slide, modal rise, progress-bar fill, success pop —
  all disabled under `prefers-reduced-motion`.
- Accessibility: focus-visible rings, aria labels on icon buttons and dialogs,
  `aria-live` result count and toasts, Escape closes overlays, keyboard-openable
  product cards.

## 7. Tech notes

- **Single file:** `index.html` (~1,100 lines) — HTML + CSS + vanilla JS.
- **Zero dependencies:** no frameworks, CDNs, fonts, or image requests.
- **State:** one JS object (`category`, `sort`, `query`, `cart`, `wishlist`,
  `detail`, `checkoutStep`); cart lines keyed by product + size.
- **Money:** Indian digit grouping via `toLocaleString("en-IN")` (₹1,499).
- **Validation:** Indian mobile (`^[6-9]\d{9}$`), 6-digit PIN, UPI ID pattern,
  card length + MM/YY expiry with live card-number spacing.

## 8. What I'd test / build next

- A/B test the free-shipping threshold (₹999 vs ₹1,499) against average order value.
- PIN-code delivery estimate on the product page, before add-to-bag.
- Size-recommendation helper ("Between sizes? Size up for kurtis").
- Hindi toggle for Tier-2/3 shoppers; recently-viewed rail; address book.
- Real photography direction + a Figma component library mirroring this system.

---

*Designed & built by **Mohit Panchariya** as a UI/UX portfolio concept.
KartBazaar is fictional — any resemblance to a real store is coincidental.*
