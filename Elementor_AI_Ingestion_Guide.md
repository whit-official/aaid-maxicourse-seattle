# Elementor AI Ingestion Guide

This guide is designed for the WordPress developer. If you are rebuilding the HTML provided in `index-clean.html` into **native Elementor widgets** using Elementor AI (Code to Layout), use the prompts below. 

Elementor AI works best when fed one `<section>` at a time. Open `index-clean.html` in your code editor, copy the corresponding HTML block, and paste it into Elementor AI along with the specific prompt provided below.

---

## 1. Hero Section
**HTML to copy:** `<section id="hero">` to `</section>`
**Elementor AI Prompt:**
> "Convert this HTML into a native Elementor container layout. Set the background to a video background using the URL in the code. Create a two-column layout for the content and the 'Apply & Reserve' button. Ensure the heading uses the H1 tag and keep the text content exactly as written. Apply Tailwind-like padding and margins using Elementor's native spacing."

## 2. The Problem Section
**HTML to copy:** `<section id="problem">` to `</section>`
**Elementor AI Prompt:**
> "Convert this HTML into an Elementor flexbox layout. Create a 3-column grid for the pain point cards. Use native Elementor Icon Box widgets or Image Box widgets for the cards, pulling the SVG icons from the HTML. Ensure the hover effects (lift and border color change) are applied in the Elementor Advanced settings. Keep the bold text in the bridge copy exactly as formatted."

## 3. Guide / Why Choose AAID Section
**HTML to copy:** `<section id="program-overview">` to `</section>`
**Elementor AI Prompt:**
> "Build this section using Elementor containers. Create a 3-column row for the animated number counters using Elementor's native Counter widget. Below that, create a 2-column grid for the faculty members. For the faculty cards, use Image Box widgets with the images set to 160x160px. Ensure the mobile view collapses to 1 column."

## 4. The Plan Section
**HTML to copy:** `<section id="plan">` to `</section>`
**Elementor AI Prompt:**
> "Convert this 3-step process into an Elementor layout. Use a 3-column container setup. Recreate the numbered circles and the connecting line using Elementor borders or dividers. Keep the typography hierarchy (H3 for step titles, paragraph for descriptions) intact."

## 5. Pricing / Mid-Page CTA
**HTML to copy:** `<section id="pricing">` to `</section>`
**Elementor AI Prompt:**
> "Create a 3-column pricing table layout using Elementor. The middle column ('Early Bird') should be highlighted with a 'Best Value' badge and a darker background color. Use Elementor Button widgets for the CTAs at the bottom of each pricing card."

## 6. Social Proof (Video & Logo)
**HTML to copy:** `<section id="social-proof">` to `</section>`
**Elementor AI Prompt:**
> "Convert this section into an Elementor layout. Use the native Elementor Video widget for the YouTube embed. Below the video, add an Image widget for the AAID logo and apply a CSS filter in Elementor to make it grayscale, changing to full color on hover."

## 7. The Stakes (Parallax)
**HTML to copy:** `<section id="stakes">` to `</section>`
**Elementor AI Prompt:**
> "Build this section with a background image set to 'Attachment: Fixed' to create a parallax effect. Add a dark background overlay. Create a 2-column layout inside. The left column should have a dark, semi-transparent background, and the right column should have a blue, semi-transparent background. Keep the text and SVG icons exactly as provided."

## 8. ROI Calculator
**HTML to copy:** `<section id="roi-calculator">` to `</section>`
**Elementor AI Prompt:**
> "This section contains a custom JavaScript calculator. Please wrap the entire form and result `<div>` inside a single Elementor HTML widget to preserve the custom IDs and functionality. Do not attempt to convert the input fields into Elementor Form widgets, as they require the custom JavaScript attached to them to calculate the formula."

## 9. Webinar Sign-Up & Curriculum
**HTML to copy:** `<section id="webinar">` to `</section>`
**Elementor AI Prompt:**
> "Create a 2-column layout. On the left, use Text Editor widgets for the curriculum preview list. On the right, use an Elementor Form widget to replace the HTML form. Set the form fields to First Name, Last Name, Email, and Phone. Configure the submit button to match the styling provided."

## 10. Final CTA & Footer
**HTML to copy:** `<section id="credentialing">` and `<footer>`
**Elementor AI Prompt:**
> "Convert the CTA section into a centered Elementor container with a large heading and a button widget. For the footer, create a 3-column layout using Elementor's native footer builder features. Include the logo, quick links (using Icon List or Menu widgets), and contact information."

---

### Important Note on Custom CSS & JS
Even when using Elementor AI to generate the visual layout, you must still enqueue the provided `styles.css` and the custom vanilla JavaScript found at the bottom of `index-clean.html`. The CSS handles complex hover states, tooltips, and Elementor overrides, while the JS powers the ROI calculator, sticky nav blur, and scroll reveal animations.
