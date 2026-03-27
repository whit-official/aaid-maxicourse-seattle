# Backend Setup Guide

This guide is for the WordPress developer handling the backend configuration for the AAID Seattle MaxiCourse marketing page. It covers form handling, custom code injection, and asset management.

## 1. Theme & Plugin Requirements

To ensure maximum compatibility and performance, the following setup is recommended:

*   **Theme:** Hello Elementor (or a lightweight child theme). This prevents conflicts with existing theme styles.
*   **Page Template:** Use **Elementor Canvas** for this specific landing page. The provided HTML includes its own header (sticky nav) and footer. Using Elementor Canvas ensures the default WordPress header and footer are not rendered, preventing duplicate navigation bars.
*   **Required Plugins:**
    *   Elementor (Free)
    *   Elementor Pro (Required for custom CSS, advanced forms, and motion effects)
    *   WPCode (or similar, for injecting scripts into the `<head>` and `<footer>` if not using Elementor Custom Code)

## 2. Enqueuing Assets

The landing page relies on Tailwind CSS via CDN, a custom stylesheet (`styles.css`), Adobe Typekit fonts, and custom vanilla JavaScript.

### A. CSS & Fonts (Head)

Inject the following into the `<head>` of the landing page:

```html
<!-- Tailwind CSS (CDN) -->
<script src="https://cdn.tailwindcss.com"></script>

<!-- Tailwind Config -->
<script>
  tailwind.config = {
    theme: {
      extend: {
        colors: {
          primary:   '#0a5190',
          'primary-dark': '#083d6e',
          accent:    '#7b2c6a',
          'accent-light': '#9b3d88',
          teal:      '#007297',
          'teal-dark': '#005a78',
          dark:      '#222222',
          muted:     '#54514a',
        },
        fontFamily: {
          sans: ['Gotham', 'ui-sans-serif', 'system-ui', 'sans-serif'],
          heading: ['"ITC Avant Garde Gothic Pro"', 'Gotham', 'ui-sans-serif', 'sans-serif'],
        },
      }
    }
  }
</script>

<!-- Adobe Typekit -->
<link rel="stylesheet" href="https://use.typekit.net/cwt1irz.css" />
```

**Custom CSS (`styles.css`):**
Copy the contents of `styles.css` and paste it into **Elementor > Page Settings > Advanced > Custom CSS** for this specific page.

### B. JavaScript (Footer)

The interactive elements (hamburger menu, scroll animations, ROI calculator) require the vanilla JavaScript block found at the bottom of `index-clean.html`.

1.  Extract the `<script>` block from the bottom of `index-clean.html` (lines ~1130 to the end).
2.  Inject this script into the footer of the page using Elementor Custom Code (Elementor > Custom Code > Add New > Location: `<body> - End`) or WPCode, ensuring it only loads on this specific landing page.

## 3. Form Handling

There are two forms on the page:

1.  **Webinar Sign-Up Form** (First Name, Last Name, Email, Phone)
2.  **Curriculum PDF Request Form** (First Name, Last Name, Email, Message)

The provided HTML includes standard `<form>` tags with front-end validation and a basic JavaScript toggle to show a "Thank You" message. **They do not currently process data.**

### Recommended Approach: Elementor Pro Forms

For robust backend handling, replace the raw HTML forms with **Elementor Pro Form Widgets**:

1.  Delete the `<form id="...">` blocks from the HTML structure.
2.  Insert an Elementor Form widget in their place.
3.  Recreate the fields to match the original design.
4.  Configure **Actions After Submit**:
    *   **Email:** Send notifications to `info@seattlemaxicourse.com`.
    *   **Redirect / Message:** Configure the success message to match the design of the hidden `#webinar-thanks` or `#curriculum-thanks` divs.
    *   **CRM Integration:** Connect to Mailchimp, ActiveCampaign, or HubSpot via Elementor's native integrations to capture leads.

### Alternative Approach: Webhooks

If you must keep the raw HTML forms:

1.  Add an `action` attribute to the `<form>` tags pointing to a webhook URL (e.g., Zapier, Make.com).
2.  Change the `method` to `POST`.
3.  You will need to modify the existing JavaScript form submission handlers (found in the footer script) to use `fetch()` or `XMLHttpRequest` to send the data asynchronously before displaying the "Thank You" message.

## 4. Media & Asset Hosting

*   **Images:** The images are currently hotlinked from `seattlemaxicourse.com`. It is recommended to download these assets and upload them to the WordPress Media Library, then update the `src` attributes in the HTML to point to the local URLs.
*   **Video:** The hero background video (`hero-seattle-maxicourse-opening.mp4`) should be hosted locally or via a CDN (like AWS S3 or Cloudflare) to ensure fast loading times. Update the `<source src="...">` attribute accordingly.
*   **Parallax Background:** The background image for the Stakes section is set via an inline style. Ensure this image is uploaded to the Media Library and the URL is updated.
