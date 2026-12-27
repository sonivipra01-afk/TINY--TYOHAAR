# Tiny Tyohaar — GitHub Pages + SEO learning website

## Publish on GitHub
1. Sign in to https://github.com and create a **public** repository named `tiny-tyohaar`.
2. Upload all files in this folder to the repository's root (main) folder.
3. Open **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
5. Your site should publish at `https://YOUR-USERNAME.github.io/tiny-tyohaar/` (replace YOUR-USERNAME).

## Update your real website address
Before Search Console setup, replace `https://YOUR-USERNAME.github.io/tiny-tyohaar/` with your exact published URL in:
- `index.html` (canonical link)
- `sitemap.xml` (homepage URL)
- `robots.txt` (sitemap URL)
Upload the updated files to GitHub.

## Request indexing in Google Search Console
1. Visit https://search.google.com/search-console.
2. Click **Add property** and choose **URL prefix**.
3. Paste the exact published URL, including https:// and the ending slash.
4. Verify ownership using the method Google provides. For a GitHub Pages URL-prefix property, downloading Google's HTML verification file and uploading it to the repository root is often practical. Follow the exact on-screen instructions.
5. After verification, use the URL Inspection bar at the top and enter your homepage URL.
6. Click **Test Live URL**. If Google can access it, click **Request indexing**.
7. Open **Sitemaps** in the left menu, enter `sitemap.xml`, and click **Submit**.
8. Later, check **Indexing → Pages** for indexing status or issues.

Request indexing is not a guarantee. Google decides whether and when to index a page; it may take days or longer.

## Learn SEO on this site
- Title tag and meta description are in the `<head>` of `index.html`.
- Use one clear H1 heading and helpful H2 section headings.
- Practice natural keywords: kids wear, kids ethnic wear, kids festive wear, girls ethnic dresses, boys kurta sets.
- Navigation links are internal links.
- The Style Journal demonstrates useful content topics.
- `robots.txt` and `sitemap.xml` help search engines discover the page.

## Optional: add Google Analytics 4
Create a GA4 property at https://analytics.google.com, copy your web stream Measurement ID (G-XXXXXXXXXX), then paste the Google tag supplied by Google inside the `<head>` of `index.html`, before `</head>`. Replace the sample ID with yours, upload the updated file and check GA4 Realtime.

This is a demo learning website. Replace the sample contact email, add real product photos/details and genuine business contact information before using it as a live store. The illustrated collections are examples, not products for sale.
