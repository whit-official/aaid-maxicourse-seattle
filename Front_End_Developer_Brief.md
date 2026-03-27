# Front-End Developer Brief

This brief outlines the design system, component architecture, and styling rules used in the AAID Seattle MaxiCourse marketing page. Use this as a reference when translating the HTML into Elementor widgets or when extending the design.

## 1. Design System & Global Styles

The design relies on a specific color palette, typography stack, and spacing rhythm, primarily managed through Tailwind CSS utility classes.

### Color Palette

Set these as Global Colors in Elementor (`Site Settings > Global Colors`):

| Color Name | Hex Code | Usage |
| :--- | :--- | :--- |
| **Primary Blue** | `#0a5190` | Primary buttons, active states, key headings, sticky nav background |
| **Primary Dark** | `#083d6e` | Button hover states, deep backgrounds |
| **Accent Purple** | `#7b2c6a` | Secondary buttons (e.g., Register CTA in nav), highlights |
| **Accent Light** | `#9b3d88` | Accent hover states |
| **Teal** | `#007297` | Icons, secondary highlights, ROI calculator accents |
| **Teal Dark** | `#005a78` | Gradient ends, deep teal accents |
| **Dark Text** | `#222222` | Body text, standard headings |
| **Muted Text** | `#54514a` | Subtitles, secondary text, form labels |

### Typography

Set these as Global Fonts in Elementor (`Site Settings > Global Fonts`):

*   **Headings (H1-H6):** `ITC Avant Garde Gothic Pro` (loaded via Adobe Typekit `https://use.typekit.net/cwt1irz.css`). Fallbacks: `Gotham`, `sans-serif`.
*   **Body Text:** `Gotham` (or a similar clean sans-serif like `Montserrat` or `Helvetica Neue`).
*   **Base Size:** 16px (1rem) for standard body text.

### Spacing & Layout

*   **Container Width:** The maximum width for content sections is generally `max-w-7xl` (1280px) or `max-w-5xl` (1024px) for narrower reading columns.
*   **Section Padding:** Standard sections use `py-20` (80px) on mobile and `lg:py-28` (112px) on desktop.
*   **Border Radius:** Cards and inputs use a generous border radius: `rounded-xl` (12px) or `rounded-2xl` (16px).
*   **Buttons:** CTAs are typically pill-shaped (`rounded-full`) with generous padding (e.g., `px-8 py-4`).

## 2. Key Components & Interactions

When rebuilding components in Elementor, pay attention to these specific interactions defined in `styles.css`:

### A. Sticky Navigation (`#main-nav`)
*   **Behavior:** The navigation bar is fixed to the top (`fixed top-0`).
*   **Scroll Effect:** When the user scrolls past 50px, JavaScript adds the `.scrolled` class. This class applies a backdrop blur (`backdrop-blur-md`), adds a subtle drop shadow, and makes the background slightly transparent (`bg-primary/95`).
*   **Tooltips:** The desktop navigation links have speech bubble tooltips that appear on hover. These are powered entirely by CSS (`.nav-tooltip-wrap` and `.nav-tooltip`).

### B. Cards (Problem Section & The Plan)
*   **Hover Lift:** Cards use the `.card-hover` class, which translates them up by 5px (`transform: translateY(-5px)`) and increases the box shadow on hover.
*   **Border Highlight:** The Problem cards have a transparent border that turns primary blue on hover (`border-color: #0a5190`).

### C. Buttons (`.btn-cta`)
*   **Hover State:** Buttons use the `.btn-cta` class. On hover, they lift slightly (`translateY(-2px)`) and the background color darkens.
*   **Focus State:** Accessibility is critical. Buttons have a clear focus ring (`:focus-visible { outline: 3px solid #0a5190; }`).

### D. Animations (`.reveal`)
*   **Scroll Reveal:** Elements with the `.reveal` class fade in and slide up as they enter the viewport.
*   **Implementation:** This is handled by an Intersection Observer in the custom JavaScript. If using Elementor, you can replace this by applying Elementor's native "Entrance Animation: Fade In Up" to the widgets.

### E. ROI Calculator (`#roi-calculator`)
*   **Functionality:** This is a custom JavaScript component. It listens for input changes on the four fields, calculates the result based on the formula `(Patients * (Implant % / 100) * (Conversion % / 100) * Production)`, and formats the output as currency.
*   **Animation:** When the "Calculate" button is clicked, the result number pulses briefly (`animation: pulse-value 0.5s ease`).

## 3. Elementor Overrides

Elementor sometimes injects default margins or padding that can break the custom layout. The `styles.css` file includes a section titled `/* ─── Elementor Overrides ─── */`.

If you embed the HTML using an Elementor HTML widget, these overrides ensure the content stretches full-width and removes unwanted gaps.

```css
.elementor-widget-html .aaid-section {
  width: 100vw;
  position: relative;
  left: 50%;
  right: 50%;
  margin-left: -50vw;
  margin-right: -50vw;
}
```

## 4. Mobile Responsiveness

The design is strictly mobile-first.

*   **Breakpoints:** Uses standard Tailwind breakpoints (`sm: 640px`, `md: 768px`, `lg: 1024px`, `xl: 1280px`).
*   **Hamburger Menu:** On mobile, the navigation collapses into a hamburger menu. The drawer is a full-screen overlay (`fixed inset-0`) that traps focus and prevents body scrolling when open.
*   **Faculty Grid:** The faculty section is 1 column on mobile and 2 columns on desktop to accommodate the larger (160x160px) photos.
