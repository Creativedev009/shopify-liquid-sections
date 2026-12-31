<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4a0e24,55:7a1738,100:b03a5b&height=200&section=header&text=Shopify%20Liquid%20Sections&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Six%20free%20Online%20Store%202.0%20sections%20for%20Dawn%20and%20Dawn-based%20themes&descSize=17&descAlignY=58&animation=fadeIn" alt="Shopify Liquid Sections" width="100%" />

**Production-quality sections you can drop into any Dawn store. No apps, no jQuery, no monthly fees.**

<img src="https://img.shields.io/badge/Shopify-Online_Store_2.0-7AB55C?style=flat-square&logo=shopify&logoColor=white" alt="Online Store 2.0" />
<img src="https://img.shields.io/badge/Theme-Dawn_compatible-4a0e24?style=flat-square" alt="Dawn compatible" />
<img src="https://img.shields.io/badge/JavaScript-Vanilla_only-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="Vanilla JavaScript" />
<img src="https://img.shields.io/badge/Accessibility-Keyboard_and_screen_reader_ready-7a1738?style=flat-square" alt="Accessible" />
<img src="https://img.shields.io/badge/Licence-MIT-2ea44f?style=flat-square" alt="MIT licence" />

</div>

---

## The sections

| Section | What it does | Good for |
|---|---|---|
| 🛒 [**Sticky add to cart**](sections/sticky-add-to-cart.liquid) | A compact buy bar that slides in after the shopper scrolls past the main buy buttons. Stays in sync with the selected variant, price and image, and opens Dawn's cart drawer. | Long product pages, mobile shoppers |
| ↔️ [**Before / after slider**](sections/before-after-slider.liquid) | Draggable comparison slider with touch, pointer and arrow-key support. The handle is a real range input, so screen readers announce its position. | Skincare, cleaning, home, fitness |
| ❓ [**FAQ accordion**](sections/faq-accordion.liquid) | Smooth accordion built on native `<details>`, so it works with JavaScript off. Optional FAQPage structured data for search engines. | Product pages, shipping and returns pages |
| ⏳ [**Countdown timer**](sections/countdown-timer.liquid) | Fixed end date or evergreen mode that starts on first visit. On expiry it can show a message, hide itself, or sit at zero. Tabular digits, zero layout shift. | Sales, launches, shipping cut-offs |
| 🛡️ [**Trust badges**](sections/trust-badges.liquid) | Reassurance row with a built-in inline SVG icon set: delivery, returns, secure checkout, support, guarantee, sustainability and more. No JavaScript at all. | Under the buy buttons, cart, footer |
| 🎬 [**Shoppable video**](sections/shoppable-video.liquid) | Uploaded video or YouTube / Vimeo embed with a product card overlaid on it. Muted autoplay only while on screen, never for reduced-motion visitors. | Product demos, UGC, tutorials |

Every section is self-contained in a single `.liquid` file: markup, scoped CSS, vanilla JavaScript where needed, and full theme-editor settings for text, colours, spacing and layout. A merchant can configure everything without touching code.

## Install

1. In your Shopify admin, go to **Online Store → Themes → … → Edit code**.
2. Open the **Sections** folder and choose **Add a new section**.
3. Name it exactly as the file you want, for example `sticky-add-to-cart`.
4. Delete the placeholder code, paste in the full contents of that file from this repo, and save.
5. Go to **Customize**, open the template you want, choose **Add section**, and pick the new section from the list.

Repeat for each section you want. That is all: no assets to upload, no settings to wire up, nothing added to your theme's global CSS or JavaScript.

> Tip: duplicate your live theme first and add the sections to the copy. Preview, then publish when you are happy.

## Compatibility

- **Online Store 2.0 themes**, built and checked against **Dawn** conventions (`.page-width`, cart drawer, `window.routes`).
- Sticky add to cart opens Dawn's cart drawer when it is present and falls back to a normal add-to-cart post on themes without one.
- Works on product, collection, page and home templates. Sticky add to cart is enabled on product templates.
- Mobile-first responsive layouts, 48px minimum touch targets, visible focus states.
- Respects `prefers-reduced-motion` in every animation and in video autoplay.
- No external requests: icons are inline SVG, fonts and images come from your own theme.

## Customisation

Each section exposes its own settings in the theme editor:

- **Text:** headings, labels, button text and messages.
- **Colours:** backgrounds, text, accents and buttons, per section.
- **Spacing:** top and bottom padding, corner radius, content width.
- **Behaviour:** autoplay, loop, single-open accordions, timer mode and expiry action, slider start position, aspect ratios.

CSS is scoped to the section instance (`#sls-…-{{ section.id }}`), so you can add the same section twice with different colours and they will never clash. Class names are prefixed with `sls-` to stay out of your theme's way.

## FAQ

**Do I need an app or a subscription?**
No. These are plain theme sections. Once pasted in, they are part of your theme and cost nothing to run.

**Will they slow my store down?**
Each section ships only its own CSS and, where needed, a small vanilla JavaScript block. There are no libraries, no icon fonts and no third-party requests. Trust badges ship no JavaScript at all.

**Can I use them on a theme that is not Dawn?**
Yes, on any Online Store 2.0 theme. You may want to adjust colours and spacing in the theme editor to match. The sticky bar's cart-drawer behaviour is Dawn-specific, with a form-post fallback elsewhere.

**Can I change the code?**
Please do. The licence is MIT. Rename classes, restyle, translate the labels: it is yours.

**The countdown end date: which timezone?**
Fixed mode uses the shopper's local timezone, which is what most sale banners want. Evergreen mode stores the end time in the shopper's browser and restarts after expiry.

**Is the FAQ structured data safe to enable?**
Yes, as long as the same questions are not already marked up elsewhere on the page. Duplicate FAQ markup can confuse search engines, which is why the toggle is off by default.

## Licence

MIT. Free for personal and commercial stores. See [LICENSE](LICENSE).

## About the author

Built by **Jasmeet Saini**, a WordPress, WooCommerce and Shopify developer with 6+ years of WordPress and 5+ years of Shopify work for clients in the USA, Canada, Europe, South Africa and India. Custom plugins, Liquid themes, and AI tools that save real time.

- 🌐 Portfolio: [creativesolutiondev.com](https://creativesolutiondev.com)
- 💼 LinkedIn: [linkedin.com/in/jasmeet-saini-aa326320a](https://www.linkedin.com/in/jasmeet-saini-aa326320a)
- 🐙 GitHub: [github.com/Creativedev009](https://github.com/Creativedev009)

**Need a section, a theme build, or a store fix?** [Get in touch through my portfolio](https://creativesolutiondev.com). I am open to remote roles and freelance projects, and I can start immediately.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:b03a5b,55:7a1738,100:4a0e24&height=100&section=footer" alt="" width="100%" />

</div>
