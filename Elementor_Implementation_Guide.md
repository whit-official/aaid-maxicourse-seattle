# AAID Seattle MaxiCourse — WordPress & Elementor AI Implementation Guide

This document provides step-by-step instructions for implementing the new single-page marketing experience into your WordPress site using Elementor and Elementor AI.

The provided design uses **Tailwind CSS** via a CDN and vanilla JavaScript, which means it can be dropped into Elementor very cleanly without conflicting with your existing theme, provided you follow the setup steps below.

---

## 1. File Structure Overview

You have received two core files:
1. `index-clean.html` — The complete structure of the page, including the HTML markup and the inline JavaScript block at the bottom.
2. `styles.css` — The custom CSS rules (hover effects, animations, Elementor overrides) separated from the HTML.

*Note: The HTML file pulls in Tailwind CSS via CDN (`<script src="https://cdn.tailwindcss.com"></script>`). This is the fastest way to implement the design exactly as built without needing to compile a custom Tailwind build on your WordPress server.*

---

## 2. Pre-Requisites in WordPress

Before building the page, ensure the following settings are configured in WordPress and Elementor:

### A. Create a New Page
1. Go to **Pages > Add New**.
2. Title the page (e.g., "MaxiCourse 2026 Seminar").
3. In the **Page Attributes** or **Template** settings (usually on the right sidebar), change the template from "Default Template" to **Elementor Canvas**.
   - *Why?* "Elementor Canvas" strips away your theme's default header and footer. Because this HTML file includes its own sticky navigation and custom footer, using Canvas ensures there are no duplicate headers or layout conflicts.

### B. Enable Unfiltered Uploads (Optional but recommended)
If you plan to host the hero video (`hero-seattle-maxicourse-opening.mp4`) directly in your WordPress Media Library rather than hotlinking it from the existing site URL, ensure your server allows `.mp4` uploads and that the file size limit is high enough.

---

## 3. Implementation Methods

There are two ways to implement this code in Elementor. **Method A** is the fastest and preserves the code exactly as written. **Method B** breaks it into Elementor sections for easier visual editing later.

### Method A: The Single HTML Widget Approach (Recommended for Exact Fidelity)

Because the provided HTML is a complete, self-contained layout, the easiest way to deploy it is to drop it into a single Elementor HTML widget.

**Step 1: Add the Custom CSS**
1. Open the page in the Elementor Editor.
2. Click the **Settings** gear icon in the bottom left corner of the Elementor panel.
3. Go to the **Advanced** tab and find the **Custom CSS** section. *(Note: This requires Elementor Pro).*
4. Open the provided `styles.css` file, copy all the contents, and paste them into this Custom CSS box.
5. *Alternative if you don't have Elementor Pro:* Go to your WordPress Dashboard > **Appearance > Customize > Additional CSS** and paste the CSS there.

**Step 2: Add the HTML & JS**
1. In the Elementor editor, drag an **HTML Widget** onto the blank canvas.
2. Open the provided `index-clean.html` file in a text editor.
3. Copy everything from the opening `<script src="https://cdn.tailwindcss.com">` tag all the way down to the closing `</script>` tag at the very bottom of the file (which contains the vanilla JavaScript).
   - *Note: You do not need to copy the `<html>`, `<head>`, or `<body>` tags, as Elementor already generates these.*
4. Paste this code into the HTML Code box in the Elementor widget panel.
5. Click **Update** or **Publish**.

**Step 3: Preview and Test**
1. View the live page (do not rely solely on the Elementor editor preview, as scripts sometimes don't execute fully inside the editor).
2. Test the sticky navigation, scroll animations, ROI calculator, and mobile hamburger menu.

---

### Method B: Section-by-Section Build (Recommended for Future Visual Editing)

If you want your team to be able to edit text and images using Elementor's visual interface (rather than editing code), you can rebuild the structure using Elementor's native widgets, augmented by Elementor AI.

**Step 1: Global Settings**
1. Go to **Elementor > Site Settings > Global Colors**.
2. Add the custom brand colors so they are easily accessible:
   - Primary: `#0a5190`
   - Teal: `#007297`
   - Accent: `#7b2c6a`
   - Dark: `#222222`
3. Go to **Site Settings > Global Fonts** and ensure your primary heading font is set to *ITC Avant Garde Gothic Pro* (if connected via Typekit/Adobe Fonts) and body text is set to *Gotham* or a suitable fallback like *Montserrat*.

**Step 2: Using Elementor AI to Generate Sections**
Elementor AI can read HTML and generate native Elementor layouts. You can take the HTML file section by section and prompt Elementor AI to build it.

1. Add a new Section/Container in Elementor.
2. Click the **Elementor AI** icon (sparkles) in the widget panel.
3. Choose **"Build with AI"** or **"Code to Layout"** (depending on your version).
4. Paste the HTML for a specific section (e.g., the `<section id="problem">` block) into the AI prompt.
5. **Prompt Example:** *"Convert this HTML into a native Elementor flexbox container layout. Maintain the 3-column grid structure and apply the text content exactly as written."*

**Step 3: Rebuilding Interactive Elements Manually**
Some elements in the provided code rely on custom vanilla JavaScript. If you use Method B, you will need to map these to Elementor's native features:
- **Sticky Nav:** Build a header template in Elementor Theme Builder and set Motion Effects > Sticky to "Top".
- **Scroll Animations:** Instead of the custom `.reveal` class, click on any Elementor widget, go to **Advanced > Motion Effects**, and set the Entrance Animation to "Fade In Up".
- **ROI Calculator:** Elementor Forms do not natively support complex math calculations. You will need to use the **HTML Widget** specifically for the `<section id="roi-calculator">` block and include the corresponding JavaScript for that specific section.

---

## 4. Connecting the Forms

The provided HTML includes two forms: the **Webinar Sign-Up** and the **Curriculum PDF Request**. Currently, these are front-end only (they show a "Thank You" message but do not send data to a server).

To make these functional in WordPress:

**Option 1: Use Elementor Pro Forms**
1. Delete the `<form>` HTML from the code.
2. Drag an **Elementor Form Widget** into that space.
3. Recreate the fields (First Name, Last Name, Email, Phone).
4. In the form settings, go to **Actions After Submit** and set it to **Email** (to send to `info@seattlemaxicourse.com`) and **Redirect** (to a custom thank you page) or **Mailchimp/ActiveCampaign** to add them to your CRM.

**Option 2: Keep the HTML Forms and use a Webhook (Advanced)**
1. In the HTML code, change the `<form>` tag to include an action URL: `<form action="YOUR_WEBHOOK_URL" method="POST">`.
2. You can use a service like Zapier or Make.com to catch the form submission and route it to your email or CRM.

---

## 5. Troubleshooting Common Issues

| Issue | Solution |
| :--- | :--- |
| **Tailwind styles aren't loading** | Ensure `<script src="https://cdn.tailwindcss.com"></script>` is included at the very top of your HTML widget or injected into the `<head>` via a plugin like "Insert Headers and Footers". |
| **Fonts look wrong** | Ensure the Typekit stylesheet `<link rel="stylesheet" href="https://use.typekit.net/cwt1irz.css" />` is included in the page head. |
| **Hero video doesn't autoplay on mobile** | Mobile browsers block autoplay unless the video is muted. Ensure the `<video>` tag retains the `muted` and `playsinline` attributes. |
| **Elementor adds weird spacing around sections** | Elementor sometimes adds default padding. Add the class `.aaid-section` to your Custom CSS (included in `styles.css`) to strip Elementor's default margins. |
| **Links jump abruptly instead of smooth scrolling** | The `styles.css` file includes `html { scroll-behavior: smooth; }`. If it still jumps, check if your WordPress theme has a conflicting JS script overriding anchor links. |

---
*End of Guide*
