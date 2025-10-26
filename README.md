# Weekly Offerings Gazette - Static Blog

## Description

This is a clean, responsive, and SEO-optimised static blog built with pure HTML and CSS. The blog serves as a content hub for the main website, [cataloguethisweek.com](https://cataloguethisweek.com/), providing professional analysis, smart shopping strategies, and in-depth guides on supermarket flyers from around the world.

The project is designed to be lightweight, fast, and easy to maintain, with no reliance on JavaScript or external frameworks. The current theme is **"Magazine / Editorial"** with a **"Professional & Authoritative"** tone, and the content is written in **UK English**.

## Features

-   **Fully Responsive:** Mobile-first design that looks great on all devices.
-   **Magazine / Editorial Theme:** A sophisticated and clean design with a professional colour palette, the 'Playfair Display' font, and classic layout elements to create a high-end, authoritative user experience.
-   **SEO Optimised:** Uses semantic HTML tags (`<article>`, `<nav>`, `<aside>`), proper heading structure, and unique meta tags for each page to ensure high visibility on search engines.
-   **Pure HTML & CSS:** No JavaScript, ensuring rapid load times and simplicity of maintenance.
-   **Consistent UI:** A unified header, layout, and footer across all pages for a professional and cohesive user experience.

## File Structure

-   `index.html`: The main homepage of the blog.
-   `styles.css`: A single CSS file containing all styles for the entire site.
-   `offers.html`: A sub-page providing an overview of offer categories available on the main site.
-   `about.html`: A sub-page detailing the mission of the Weekly Offerings Gazette.
-   `contact.html`: A sub-page with contact information.
-   `*.html` (e.g., `uk-asda-offers.html`): Individual article pages. Each page is a self-contained HTML file.

## How to Add a New Article

1.  **Create New HTML File:** Duplicate an existing article file (e.g., `uk-asda-offers.html`) to use as a template. Name it descriptively using the format `country-brand-topic.html`.
2.  **Update Metadata:** In the `<head>` section, change the `<title>`, `<meta name="description">`, and `<meta name="keywords">` in UK English to reflect the new article's content.
3.  **Update Article Header:** Change the `<h1>` title and the `.article-meta` paragraph (publication date, category link).
4.  **Write the Content:** Replace the content inside the `.article-content` div with your new article in UK English. Use `<h2>`, `<h3>`, `<p>`, `<ul>`, and `<ol>` tags for proper structure.
5.  **Update Call-to-Action (CTA):** Change the link and text in the `.cta-section` to point to the relevant page on cataloguethisweek.com.
6.  **Update Sidebars:** To improve internal linking, open all other article pages and add a link to your new article in the "Further Analysis" widget within the `<aside>` sidebar.
7.  **Link from Homepage:** Open `index.html` and add a new `<article class="article-card">` block in the `.articles-grid` section, linking to your new HTML file. Remember to update the title (in UK English) and excerpt.
