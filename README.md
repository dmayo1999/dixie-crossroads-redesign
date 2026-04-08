# Dixie Crossroads Restaurant — Website Redesign Pipeline
**Prepared by:** David Gibson · [dgib.me](https://dgib.me)
**Date:** June 2025
**Business:** Dixie Crossroads Restaurant · Titusville, FL
**Current site:** https://dixiecrossroads.com

---

## QUICK REFERENCE

| Field | Detail |
|-------|--------|
| Owners | Laurilee Thompson (Co-Owner) · Clay Townsend (President) |
| Email | sales@dixiecrossroads.com |
| Phone | (321) 268-5000 |
| Address | 1475 Garden Street, Titusville, FL 32796 |
| Hours | 11am–9pm daily · Closed Thanksgiving, Christmas Eve, Christmas Day |
| TripAdvisor | 4.3 ★ / 2,896 reviews · #1 restaurant in Titusville |
| Years in business | 43 years (est. 1983) |
| Category | Seafood Restaurant (Brevard County institution) |
| Project tier | Complex — large menu, online ordering integration, group seating | 
| Recommended price | **$1,400** |
| Priority | HIGH — 43-year institution with a dated template that tells none of the story |

---

## PART 1: IMPLEMENTATION PLAN

### 1. Design Direction

**Color Palette**
Preserve and elevate the existing Dixie Crossroads brand identity — deep green, red, white, dark gray — but give it the premium execution it deserves for a 43-year Brevard County institution.

| Role | Color | Hex |
|------|-------|-----|
| Deep green (primary brand) | Forest green | `#006B3F` |
| Deep green (hover / alt) | Darker green | `#005230` |
| Red (accent / logo color) | Dixie Red | `#C8102E` |
| Red (hover) | Deep red | `#A00C23` |
| Background (primary) | Warm white | `#FAFAF8` |
| Background (alt sections) | Dark charcoal | `#1F2421` |
| Text (primary) | Near-black | `#222222` |
| Text (on dark) | Warm white | `#FAFAF8` |
| Dividers | Light tan | `#E8E2D5` |
| Gold accent (awards, highlights) | Warm gold | `#C9993A` |

**Typography**
- **Primary headings:** [Playfair Display](https://fonts.google.com/specimen/Playfair+Display) — Elegant serif that honors the restaurant's 40+ year heritage. Bold 700. Works beautifully in deep green.
- **Secondary headings / nav / labels:** [Montserrat](https://fonts.google.com/specimen/Montserrat) — Clean uppercase for navigation, menu category headers, CTAs. Weight 600.
- **Body copy / menu descriptions:** [Lato](https://fonts.google.com/specimen/Lato) — Warm, highly readable at all sizes. Weight 400.
- **Menu prices / callout numbers:** Montserrat 700, red or green — clean and scannable

**Mood / Vibe**
Old Florida seafood institution, unpretentious but genuinely proud. The site should feel like driving across the causeway toward the water — warm, familiar, unhurried. Think: the corn fritters arriving at the table before you've even ordered. The giant aquariums. The fish-and-turtle pond outside. The restaurant has an enormous visual story to tell — real photos of rock shrimp, the corn fritters, the open kitchen, Laurilee Thompson's conservation work — and the current site tells almost none of it. This is a pride-of-Brevard-County rebrand on a flat-fee budget.

---

### 2. Sitemap

| Page | Purpose |
|------|---------|
| **Home** | Establish the 43-year legacy, the world-famous rock shrimp, visual atmosphere, and clear "Order Online" / "Priority Seating" CTAs |
| **Menu** | Full, searchable/filterable menu — all categories, all prices, displayed beautifully on a single page with anchor navigation |
| **About** | The full Dixie Crossroads story: founding in 1983, Laurilee Thompson's Restaurateur of the Year 2023 award, conservation programs (Restore Our Shores, Shuck & Share), the fish pond, the group-friendly layout |
| **Priority Seating** | Dedicated page explaining how Priority Seating works — with the phone number, a clear explanation, and an online request form option |
| **Group Dining** | Dedicated page for parties of 20+: group coordinator contact, what the experience looks like, themed rooms and gazebo description |
| **Order Online** | Clean interstitial page before redirecting to Spoton — with a brief explanation, the phone number as a fallback, and current hours |
| **Contact** | Full contact information, embedded map, Priority Seating call info, employment section |

---

### 3. Page-by-Page Breakdown

#### HOME PAGE

**Section 1 — Hero (full-viewport)**
- Layout: Full-width video or photo background (ideally a video loop: steaming rock shrimp being poured, the corn fritter basket arriving, the pond at sunset). Dark overlay for readability.
- Headline: `World Famous Seafood Since 1983` — Playfair Display, 72px desktop / 40px mobile, warm white
- Subheadline: `Rock Shrimp · Corn Fritters · Char-Grilled Steaks · Fresh from Port Canaveral` — Montserrat 14px uppercase, letter-spacing 0.15em, tan/gold color
- CTA 1: `VIEW MENU` — green background, white text
- CTA 2: `ORDER ONLINE` — red background, white text (opens to Order Online page/Spoton)
- CTA 3 (text link below buttons): `Request Priority Seating · (321) 268-5000`
- Mobile: Stack CTAs vertically, headline 36px

**Section 2 — The Famous Starters (visual hook)**
- Layout: 3-column photo-forward cards — corn fritters, rock shrimp, clam chowder
- Each card: Full-bleed photo, name overlay (Playfair white), short 1-line description
- Background: dark charcoal (#1F2421)
- Tagline above: `The Moment You Sit Down` — Playfair italic, warm white
- No CTAs here — purely atmospheric

**Section 3 — Story Teaser**
- Layout: 2-column — left: photo of the restaurant exterior or pond; right: text block
- Headline: `Brevard County's Favorite Seafood Restaurant`
- Body (3 short paragraphs):
  - 43 years serving Titusville. Fresh shrimp and fish from Port Canaveral.
  - Kids and adults feeding fish and turtles from the bridge. Something for everyone.
  - Laurilee Thompson named **Restaurateur of the Year 2023** by the Florida Restaurant & Lodging Association.
- CTA: `Our Story →`
- Mobile: Photo on top, text below

**Section 4 — "What We're Known For" Grid**
- Layout: 4-column icon/text grid
- Items:
  - 🦐 World-Famous Rock Shrimp
  - 🌽 Free Corn Fritters on Arrival
  - 🦞 Maine Lobster & Snow Crab
  - 👨‍👩‍👧 Groups of 20+ Welcome
- Warm white background, green icon accents
- Tagline: `Something for All!` — Playfair, centered above grid

**Section 5 — Menu Highlights (3-column category cards)**
- Layout: 3 cards — Wild Ocean Shrimp · Steaks & Entrees · Combos & Specials
- Each card: Background photo, category name (Playfair white), top 3 items listed with prices, CTA link "See Full Menu →"
- This section previews the menu without duplicating it

**Section 6 — Awards & Recognition Banner**
- Full-width dark green (#006B3F) section
- Headline: `Restaurateur of the Year — 2023` — Playfair gold, large
- Subtext: `Laurilee Thompson was honored by the Florida Restaurant & Lodging Association. A recognition that reflects 40+ years of commitment to Titusville and Brevard County.`
- Conservation note: "Proud supporters of Restore Our Shores and the Shuck & Share Program."
- CTA: `Read Our Story →`

**Section 7 — Reviews Strip**
- Layout: Horizontal scroll or 3-column grid
- 3 featured Google/TripAdvisor reviews — pull real quotes:
  - "Best shrimp I have ever had in my entire life. Do yourself a favor and get a batch of 4 dozen Rock Shrimp. Half Broiled, Half Fried." — Google reviewer
  - "Hot corn fritters topped with powdered sugar when you are seated. Decadent rock shrimp with drawn butter. And oysters. Yum!" — Kathryn R., Google
  - "We always come to Dixie Crossroads when we are in town — it's a must eat. Starts with a corn fritter basket so yummy!!" — Mya D., Google
- #1 of 119 restaurants in Titusville badge (TripAdvisor) — display prominently
- Background: Light tan (#F5F0E5)

**Section 8 — Priority Seating Explainer**
- Layout: Centered, light background
- Headline: `How Priority Seating Works`
- Clarify the concept clearly: "We don't take traditional reservations — instead, we take Priority Seating Requests. Call us and we'll seat your party as close to your requested time as possible — ahead of walk-ins."
- This is currently confusing on the site — plain language explanation here will reduce confusion and friction
- CTA: `Call (321) 268-5000 and press 1`

**Section 9 — Footer**
*(see Component Specs)*

---

#### MENU PAGE

*This is the most complex page on the site. The goal: a beautiful, scannable single-page menu with anchor navigation that doesn't require off-site redirects.*

**Section 1 — Page Hero**
- Half-viewport. Background: dark charcoal with full-width photo of rock shrimp platter
- Headline: `What We're Serving Today` — Playfair white
- Note: "Our shrimp are seasonal and wild-caught from Port Canaveral, FL."

**Section 2 — Sticky Anchor Navigation Bar**
- Sticky below the main nav on scroll
- All caps Montserrat links, green background:
  `Appetizers · Soups & Salads · Sandwiches · Not Too Hungry? · Entrees · Wild Ocean Shrimp · Combos & Specials · Lobster & Snow Crab · Coconut & Bacon Shrimp · Specialty Dishes · Sides · Desserts · Kids Menu`
- Mobile: Horizontal scroll strip

**Section 3 — APPETIZERS** `id="appetizers"`
- 2-column grid layout, items with name (Montserrat bold) + description (Lato) + price (Montserrat red)
- Items:
  - Smoked Fish Dip — $9.99
  - Krabby Bites — $4.99
  - Gator Bites — $13.99
  - Wisconsin Cheddar Cheese Curds — $7.99
  - Crab Cake — $12.99
  - Old Bay Peel & Eat Shrimp — ½ lb $12.99 / 1 lb $22.99
  - Raw or Steamed Oysters (when available) — 6 for $11.99 / 12 for $21.99
  - Fried Calamari — $8.99 (with banana pepper rings)
  - Dynamite Shrimp — $12.99
  - Shrimp Cocktail — $8.99
  - ½ Dozen Coconut Shrimp — $14.99
  - ½ Dozen Bacon Wrapped Shrimp — $14.99
  - Charred Oysters (when available) — 5 for $13.99 / 10 for $23.99

**Section 4 — SOUPS & SALADS** `id="soups-salads"`
- Add-on note: "Add Fried or Grilled Shrimp or Chicken to any salad for $6"
- Items:
  - Soup of the Day — Cup $3.99 / Bowl $5.99
  - Clam Chowder — Cup $5.99 / Bowl $8.99
  - Caesar or House Salad — $5.99
  - Caesar or House Salad + Bowl of Soup — $10.99

**Section 5 — SANDWICHES & SUCH** `id="sandwiches"`
- Note: "Includes one side."
- Items: Full sandwich and po'boy list at current pricing (see below)
  - Shrimp Tacos — $14.99 (Broiled or Fried)
  - Fish Tacos — $14.99 (Broiled or Fried)
  - Veggie Burger (Beyond Meat) — $11.99
  - Catfish, Flounder, or Haddock — $17.99 (fried, broiled, or grilled)
  - Mahi Mahi — $19.99 (fried, broiled, or grilled)
  - Dixie Burger — $14.99 · Add Cheese $0.75 · Bacon $1.50 · Sauteed Onions $1.50 · Mushrooms $1.50
  - Fried Chicken Tenders — $12.99
  - Grilled or Broiled Chicken — $14.99
  - Shrimp or Fish Po'Boy — $15.99
  - Gator Po'Boy — $16.99
  - Dynamite Shrimp Po'Boy — $16.99
  - Oyster Po'Boy — $21.99

**Section 6 — ENTREES** `id="entrees"`
- Note: "Served with 2 sides. Upgrade 1 or both to premium for +$1.99 each. Fish: broiled, fried, or grilled. Shrimp: broiled or fried. Seasonings at no extra charge: Blackened · Old Bay · Caribbean Jerk · Garlic · Canaveral."
- Items:
  - Fried Chicken Tenders — $13.99
  - Grilled or Broiled Chicken Breast — $15.99
  - Bar-B-Q Ribs — Full Rack $21.99 / Half Rack $15.99
  - 8 oz. Sirloin — $20.99
  - 12 oz. Ribeye — $32.99
  - 12 oz. New York Strip — $29.99
  - Catfish, Flounder, or Haddock — Small $18.99 / Large $25.99
  - Mahi Mahi — Small $20.99 / Large $28.99 (compound butter, lobster bisque sauce, or honey Dijon soy glaze)
  - Wild Caught Salmon — $22.99 (compound butter, lobster bisque sauce, or honey Dijon soy glaze)
  - Crab Cake — 1 cake $16.99 / 2 cakes $24.99
  - Fried Oysters — Small $22.99 / Large $29.99
  - Bay Scallops — Small $17.99 / Large $24.99
  - Oysters & Small Shrimp — $29.99 · Upgrade to Medium or Rock Shrimp +$5.00
  - Fish & Small Shrimp — $23.99 · Upgrade to Mahi +$2.00 / Rock Shrimp +$5.00

**Section 7 — WILD OCEAN SHRIMP** `id="wild-ocean-shrimp"`
*This is the signature section — deserves the most visual weight on the page.*
- Full-width photo header: beautiful rock shrimp platter, broiled with drawn butter
- Intro copy: "All shrimp are seasonal and wild-caught. Served broiled or fried. Includes two sides. Seasonings at no charge: Blackened · Old Bay · Caribbean Jerk · Garlic · Canaveral."
- 4-column pricing grid (Rock Shrimp · Medium · Small · Large)
- **Rock Shrimp** (featured, slightly larger card with "Signature" badge):
  - 1 Dozen $18.99 · 1½ Dozen $24.99 · 2 Dozen $29.99 · 3 Dozen $39.99 · 4 Dozen $48.99
- **Medium Shrimp:**
  - 1 Dozen $18.99 · 1½ Dozen $24.99 · 2 Dozen $29.99 · 3 Dozen $39.99 · 4 Dozen $48.99
- **Small Shrimp:**
  - 1 Dozen $12.99 · 2 Dozen $17.99 · 3 Dozen $21.99 · 4 Dozen $23.99
- **Large Shrimp:**
  - ½ Dozen $15.99 · 1 Dozen $24.99 · 1½ Dozen $32.99 · 2 Dozen $39.99

**Section 8 — COMBOS & SPECIALS** `id="combos-specials"`
- Note: "Includes Two Sides. No Substitutions on Any Combo."
- Items (each gets its own card with description):
  - **Dixie Spectacular** — $59.99 · 1 Maine Lobster, 1 doz. Rock Shrimp, ¼ lb. Scallops, ½ lb. Snow Crab
  - **Extreme Surf & Turf** — $59.99 · 12 oz. Ribeye, 1 Maine Lobster, and Rock Shrimp
  - **Sand Point Sampler** — $25.99 · Fish, Clam Strips, Krabby Bites, and Rock Shrimp all deep fried; fries + 1 side. No subs.
  - **Cape Canaveral Special** — $39.99 · 1 doz. Small Shrimp, 2 doz. Rock Shrimp, ¼ lb. Scallops (+Maine Lobster market price)
  - **Indian River** — $29.99 · Fish (Catfish, Flounder, or Haddock), Rock Shrimp, and Scallops (+Mahi upgrade $2.00)
  - **Shellfish** — $28.99 · Small Shrimp, Rock Shrimp, & Scallops

**Section 9 — MAINE LOBSTER & SNOW CRAB** `id="lobster-crab"`
- "When available. We split and clean the Maine lobsters. Includes two sides."
- Lobster Dinner — Market Price (link to Order Online to check availability)
- Snow Crab — Market Price (link to Order Online)

**Section 10 — COCONUT OR BACON SHRIMP** `id="coconut-bacon-shrimp"`
- "Hand breaded & rolled in coconut and fried golden brown or wrapped in hickory-smoked bacon. Includes dipping sauce and two sides."
- Items:
  - ½ Dozen Bacon Wrapped Shrimp — $19.99
  - 3 Coconut & 3 Bacon Wrapped Shrimp — $19.99
  - 1 Dozen Coconut Shrimp — $29.99
  - ½ Dozen Coconut Shrimp — $19.99
  - 1 Dozen Bacon Wrapped Shrimp — $29.99
  - ½ Doz. Coconut + ½ Doz. Bacon Wrapped — $29.99

**Section 11 — SPECIALTY DISHES** `id="specialty-dishes"`
- "No sides included."
- Chicken Alfredo — $16.99 (grilled chicken, fettuccine, Alfredo sauce; blackened/Caribbean Jerk on request)
- Shrimp Alfredo — $18.99 (shrimp sautéed in butter and garlic, fettuccine, Alfredo)
- Southern Style Shrimp & Grits — $20.99 / Half Portion $12.99 (shrimp broiled with garlic, bacon, blackened seasoning, fresh mushrooms, over cheese grits, garnished with green onions)

**Section 12 — SIDES & PREMIUM SIDES** `id="sides"`
- Two-column: Regular Sides ($3.99 each) | Premium Sides ($5.99 / +$1.99 upgrade)
- Regular: Sweet Potato · Cheese Grits · Vegetables · Cup of Soup · Cole Slaw · French Fries · Baked Potato
- Premium: Loaded Baked Potato · House or Caesar Salad · Cup of Clam Chowder · Mac & Cheese

**Section 13 — DESSERTS** `id="desserts"`
- "Ask your server about our Dessert of the Day!"
- Key Lime Pie — $5.99
- Apple Crisp with Ice Cream — $6.99
- Fudge Brownie with Ice Cream — $7.99
- Cheesecake — $5.99

**Section 14 — BEVERAGES** `id="beverages"`
- Note: "We have a full bar. Ask your server for more information."
- Pepsi · Pepsi Zero · Dr. Pepper · Starry · Iced Tea · Diet Pepsi · Mug Root Beer · Mountain Dew · Tropicana Lemonade · Coffee

**Section 15 — KIDS MENU** `id="kids-menu"`
- "For kids under 12. All kids meals served with French Fries & Chocolate Pudding. Includes beverage."
- Hamburger — $6.99
- Fried Clam Strips — $6.99
- Mac & Cheese — $6.99
- Fried Chicken Tenders — $6.99
- Fish (Fried or Broiled) — $6.99
- Small Shrimp Half Dozen (Fried or Broiled) — $7.99
- Rock Shrimp Half Dozen (Fried or Broiled) — $9.99

---

#### ABOUT PAGE

**Section 1 — The Full Story**
- Layout: Editorial — full-width photo at top, then alternating 2-column text/photo blocks below
- Photo 1: Exterior / sign / parking lot establishing shot
- Headline: `Serving Brevard County Since 1983`
- Story block 1: The founding. Laurilee Thompson and the original vision — wild-caught seafood, community gathering place, Port Canaveral freshness.
- Story block 2: The rock shrimp. How they became the signature item. What makes Port Canaveral shrimp different.
- Story block 3: The experience — corn fritters arriving at the table, the fish-and-turtle pond, feeding the wildlife, themed rooms and air-conditioned gazebo.
- Story block 4: Awards and recognition — **Restaurateur of the Year 2023, Florida Restaurant & Lodging Association.** Display this prominently with the actual award/logo if available.

**Section 2 — Conservation Section**
- Green background (#006B3F), white text
- Headline: `Proud to Give Back`
- Body: Dixie Crossroads' affiliation with **Restore Our Shores** and the **Shuck & Share Program** — brief explanation of each. Contact for conservation inquiries: conservation@dixiecrossroads.com
- This section tells an important story that the current site barely mentions

**Section 3 — Community / Employment**
- Brief employment section: application hours (Mon–Thu 2–4pm)

---

#### PRIORITY SEATING PAGE

*Currently the "Priority Seating" concept is buried in the About page and confusingly explained. It needs its own destination.*

**Section 1 — Explanation Block**
- Headline: `Priority Seating — How It Works`
- Plain-language explanation:
  > "We don't take traditional reservations at Dixie Crossroads. Instead, we offer Priority Seating Requests — you call us, tell us your party size and preferred time, and we'll seat you as close to that time as possible, ahead of walk-in guests. This gives you the benefit of a reservation without us holding empty tables."
- This is genuinely confusing on the current site. One clear paragraph fixes it.

**Section 2 — How to Request**
- Phone: (321) 268-5000 and press **1** — large, clickable, obvious
- Best times to call: (suggest off-peak hours if known)
- Party size: For 20+ guests, please use the Group Dining form instead

**Section 3 — FAQ**
- "What if we're late?" · "How early can I call?" · "Does this guarantee a specific table?" — short answers

---

#### GROUP DINING PAGE

**Section 1 — Group Experience Overview**
- Headline: `Large Groups Welcome — 20+ Guests`
- Body: Description of the restaurant's group-friendly spaces (themed rooms, air-conditioned gazebo with bar)
- Contact: Phone (321) 268-5000 press **2** · Email: sales@dixiecrossroads.com

**Section 2 — Group Inquiry Form**
- Fields: Name · Phone · Email · Party Size · Preferred Date(s) · Event Type (birthday, wedding rehearsal, corporate, etc.) · Notes
- Form submits to sales@dixiecrossroads.com (replacing the current bare mailto: link)

---

#### ORDER ONLINE PAGE

*Currently the "Order Online" button links directly off-site to Spoton with no context. This creates a jarring experience.*

**Section 1 — Order Online Interstitial**
- Brief introduction: "Order for pickup or delivery through our online ordering system."
- Note current hours
- Big CTA: `GO TO ONLINE ORDER` — opens Spoton in new tab
- Fallback: "Prefer to call? (321) 268-5000" 
- Loyalty Rewards note: "Don't forget your Loyalty Rewards — sign up in the app."

---

#### CONTACT PAGE

**Section 1 — Contact Info + Map**
- Layout: 2-column — info left, Google map right
- Address: 1475 Garden Street, Titusville, FL 32796 (large, clear)
- Phone: (321) 268-5000 (tel: link)
- Email: Link to form (no bare mailto:)
- Hours: 11am–9pm daily · Closed Thanksgiving, Christmas Eve, Christmas Day
- Priority Seating: Call and press 1
- Group Dining: Call and press 2 / sales@dixiecrossroads.com

**Section 2 — Contact Form**
- Replace the current mailto: link with an actual contact form
- Fields: Name · Email · Phone · Subject (dropdown: General · Priority Seating · Group Dining · Employment · Media · Conservation) · Message

---

### 4. Component Specifications

**Navigation Bar**
- Background: Deep green (#006B3F), sticky
- Left: Dixie Crossroads logo (full wordmark — "World Famous" script + "DIXIE CROSSROADS" red serif + rock shrimp illustration)
- Center links: Home · Menu · About · Priority Seating · Group Dining · Order Online · Contact
- Text: Montserrat 12px uppercase, white
- CTA button: `ORDER ONLINE` — red (#C8102E), white text
- **Fix current issue:** Sticky header currently obscures anchor nav links — increase z-index and add scroll offset to anchor targets
- Mobile: Hamburger (white bars); full-screen green nav overlay; links stack

**Footer**
- Background: #1F2421 (dark charcoal)
- 4-column layout:
  - Col 1: Logo + tagline ("World Famous Seafood · Est. 1983")
  - Col 2: Explore — Menu · About · Priority Seating · Group Dining
  - Col 3: Visit Us — Address · Phone · Hours · Order Online link
  - Col 4: Conservation — Restore Our Shores · Shuck & Share · Contact for conservation
- Bottom bar: © 2025 Dixie Crossroads. All Rights Reserved.
- Social icons: Facebook, Instagram, Yelp, TripAdvisor — SVG, white, hover to green

**Primary CTA Button**
- Background: `#C8102E` (Dixie Red), text: `#FFFFFF`
- Montserrat 700 uppercase, padding: 14px 32px, border-radius: 2px
- Hover: `#A00C23`

**Secondary CTA Button**
- Background: `#006B3F` (green), text: `#FFFFFF`
- Same font/padding
- Hover: `#005230`

**Menu Item Row**
- Name: Montserrat 600, #222222
- Description: Lato 14px, #555555, italic
- Price: Montserrat 700, `#C8102E`, right-aligned
- Divider: 1px `#E8E2D5` between items

**Testimonial Card**
- Background: Warm white (#FAFAF8)
- 5 gold stars (★★★★★)
- Review text: Lato italic, 15px
- Reviewer name + platform badge (Google / TripAdvisor)

---

### 5. Technical Notes

**Stack:** Static HTML + Tailwind CSS + minimal vanilla JS. No WordPress dependency. Host on Netlify or Cloudflare Pages.

**Breakpoints:**
- 375px (mobile) · 768px (tablet) · 1280px (desktop)

**Menu page anchor navigation fix:**
- Add `scroll-margin-top: 140px` to each anchor section to account for dual sticky navbars (main nav + menu anchor strip)
- This directly fixes the current site's problem where the sticky header obscures anchor targets

**Online ordering integration:**
- Keep Spoton for actual order processing — but wrap it in the Order Online interstitial page described above
- If Spoton has an embeddable widget/iframe option, embed directly instead of redirecting

**SEO:**
- Title: "Dixie Crossroads | World Famous Seafood Restaurant · Titusville, FL"
- Meta desc: "Serving Brevard County since 1983. World-famous rock shrimp, corn fritters, Maine lobster, and char-grilled steaks. Dine in or order online. 11am–9pm daily."
- Structured data: Restaurant schema — name, cuisine, address, phone, hours, menu URL
- Review schema: Feature top Google/TripAdvisor reviews with markup
- Open Graph tags: Photo of rock shrimp platter as og:image — maximizes social share appearance

**Performance:**
- LCP < 2.5s on mobile
- Menu page: load all sections, but use IntersectionObserver to lazy-render menu sections not yet in viewport
- All food photos: WebP, max 800px wide for menu items, 1600px for hero
- Hero video: Use `<video autoplay muted loop playsinline>` with a poster image fallback

---

## PART 2: PRICING ANALYSIS

### Recommended Flat Fee: **$1,400**

**Scope Breakdown:**
- 7 custom-designed pages: Home, Menu (full complex build), About, Priority Seating, Group Dining, Order Online (interstitial), Contact
- Complete full-page menu build — all 13+ menu sections with anchor navigation and sticky category bar
- Contact form replacing bare mailto: link
- Group inquiry form (replacing phone-only contact for 20+ parties)
- Anchor navigation scroll offset fix
- Online ordering interstitial page
- Conservation section and Awards section for Laurilee Thompson's Restaurateur of the Year
- Local business + restaurant schema markup
- Social media meta tags (og: image, Twitter cards)
- Mobile-first responsive (375/768/1280)
- 2 rounds of revisions
- **Delivery: 14–16 days** (extra time for menu build)

**Payment Structure:**
- 50% upfront: **$700** — due at project kickoff
- 50% on delivery: **$700** — due when live site approved

**Optional Upsells:**
| Service | Price |
|---------|-------|
| Monthly maintenance (menu updates, hours, seasonal items) | $75/mo |
| Google Business Profile optimization + photo refresh | $150 one-time |
| Loyalty rewards sign-up widget embed (in-page, not just in the app) | $125 one-time |
| Staff photography coordination (coordinate a professional food/interior photo session) | Referral only |

**Why $1,400 Makes Sense:**
Dixie Crossroads is the #1-rated restaurant in Titusville on TripAdvisor with 2,896 reviews and a 43-year legacy. Laurilee Thompson just won Restaurateur of the Year from the Florida Restaurant & Lodging Association — an award that isn't featured anywhere on the current site. For a restaurant that drives out-of-town visitors (the Space Coast tourism market is real), the website is the first impression for a large percentage of new customers. A site that properly showcases the rock shrimp, tells Laurilee's story, and makes group booking easy will directly increase covers. At $1,400, this project costs less than one busy Saturday night in revenue.

**Comparison Context:**
Restaurant web design agencies in Orlando/Melbourne charge $4,000–$10,000 for comparable custom restaurant builds with full menu systems. A hospitality-focused agency would quote this project at $6,000+. At $1,400, this is a transformative investment for a Brevard County institution.

---

## PART 3: EMAIL PITCH

**To:** Laurilee Thompson or Clay Townsend
**Email:** sales@dixiecrossroads.com
**Subject:** Congratulations on Restaurateur of the Year — and a thought on your website

---

Dear Laurilee (or Clay),

Congratulations on the Restaurateur of the Year award from the Florida Restaurant & Lodging Association — that's a recognition that reflects 40+ years of commitment to Titusville and the broader community. The Restore Our Shores and Shuck & Share programs are exactly the kind of work that earns that kind of distinction.

I wanted to reach out because I was on the Dixie Crossroads website recently, and I noticed that none of that story is there. The award isn't mentioned. The conservation programs are easy to miss. The contact page is just a mailto: link. And the Priority Seating concept — which is a genuinely smart idea — is explained in a way that leaves most visitors confused about whether they can reserve a table or not.

For a restaurant with nearly 3,000 TripAdvisor reviews and 43 years of history, the website doesn't tell the story that the restaurant itself tells the moment you walk in.

I'm David Gibson, a web designer based in Brevard County (my work is at dgib.me). I specialize in building custom sites for established local businesses — sites that tell the real story of a place rather than presenting a generic template. I've already mapped out what a Dixie Crossroads redesign would look like: Laurilee's award featured prominently, the full rock shrimp menu displayed beautifully, a proper Group Dining inquiry form, and a clear Priority Seating explainer that removes the friction for first-time visitors.

For the full site — 7 pages including a complete menu build — I'd quote **$1,400**. That's 50% at the start, 50% when the site goes live, roughly 2 weeks turnaround. No ongoing platform fees.

I'd love to share what I have in mind at a time that works for you — a short call or a stop-in during your quieter hours.

Thank you for what you've built in Titusville. Dixie Crossroads is the kind of place Brevard County is lucky to have.

David Gibson
dgib.me · david@dgib.me · (your phone)

---

## PART 4: IN-PERSON / PHONE SCRIPT

**Opening:**
"Hi — my name is David Gibson, I'm a web designer in Brevard County. Is Laurilee or Clay available for just a minute? I had a thought about the Dixie Crossroads website I wanted to share."

**Bridge to the problem:**
"So I want to show you something. [Pull up brevardchiro.com on phone — oops, wrong business. Pull up dixiecrossroads.com.] Your contact page is a bare email address — there's no form, no easy way for first-time customers to reach out. And more importantly — Laurilee just won Restaurateur of the Year from the Florida Restaurant & Lodging Association. I looked for it on the website and it's not there. A 43-year institution with that kind of recognition — the site should be leading with it."

**Expand the picture:**
"A few other things: the Priority Seating concept isn't explained clearly — most people read it and think you just don't take reservations at all. And the menu, while it's all there, is hard to navigate on a phone. For a restaurant that gets visitors coming from all over for the Space Coast — people are checking the menu on their phones in the parking lot of the Kennedy Space Center deciding where to go for dinner."

**Mockup teaser:**
"I've mapped out a redesign concept — keeping your green and red, the logo, the whole vintage feel — but with the full menu displayed beautifully, the award featured, a group inquiry form, and a clear Priority Seating page. I'd love to walk you through it."

**Price drop:**
"Full site, seven pages including a complete menu build — **$1,400**. Half upfront, half when you're happy with it, about two weeks."

**Close:**
"Can I email you what I've put together? Or if you'd like, I can sit down at a quiet time — maybe before your 11am open — and walk you through it in person."

---

### Objection Handlers

**"We already have a web person."**
"That makes sense for a restaurant your size. One question — do you know why the Priority Seating anchor links get hidden by the sticky header, or why the contact page is just an email address? Those are quick fixes whoever built the site could address. If they're not responsive, I'd be happy to step in."

**"We're too busy to deal with a new website."**
"Completely understand. That's exactly why I front-load all the work on my end. I research your business, write the copy, design the pages, and send you a draft to approve. You give me two rounds of feedback and that's it. You're not managing a project — you're just approving the result."

**"$1,400 is more than we expected."**
"Given the scope — seven pages, a complete menu build, the group inquiry form, everything — agencies in Orlando would quote this at $6,000 or more. The $1,400 breaks into two $700 payments two weeks apart. For a restaurant that fills tables on a busy Saturday, this pays back in a single night."

---

## STRATEGIC NOTES

- **Highest-value pitch hook:** Laurilee Thompson's Restaurateur of the Year 2023 award is nowhere on the website. This is the most compelling single observation — lead with it. It's not a criticism of the site's design, it's a missed opportunity for a real accolade.
- **The menu is the biggest functional win.** Currently the menu loads as a single flat page with poor anchor navigation, and the sticky header hides section destinations. A properly built menu page with a sticky category bar is the feature that most directly impacts conversions.
- **Conservation angle:** Dixie Crossroads' involvement with Restore Our Shores and Shuck & Share is genuinely distinctive and community-resonant. Most restaurant websites don't have this story to tell. Feature it — it builds loyalty and differentiates from chain competitors.
- **Priority Seating explainer** is a concrete, fixable confusion point. Every customer who arrives expecting a reservation and finds a long wait is a friction point that the website could eliminate.
- **Group dining revenue:** The 20+ group business is likely a significant revenue driver. The current site makes it very hard to initiate a group booking (phone only, no form, no dedicated page). A Group Dining page with an inquiry form could directly increase bookings.
- **Tourism market:** Titusville is adjacent to the Kennedy Space Center. Visitors from out of state plan restaurant trips on their phones in advance — a mobile-optimized site with a beautiful menu directly captures this audience.
- **Best outreach:** Email to sales@dixiecrossroads.com addressed to Laurilee Thompson. She's community-facing and PR-savvy (given the FL Restaurant & Lodging Association award). A thoughtful, respectful email about the award omission will land well.
