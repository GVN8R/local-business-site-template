# Local Business Website Template

A responsive, single-page starter site for small local service businesses. The initial demo is styled for a fictional landscaping company ("Evergreen Lawn & Landscape").

## Preview locally

No build tools or dependencies are required.

```bash
python3 -m http.server 8000
```

Open http://localhost:8000 in your browser.

## Publish with GitHub Pages

This repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`.

1. Open **Settings → Pages** in the repository.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. GitHub Actions will deploy the site after each push to `main`.
4. Once the workflow succeeds, the public site URL appears in the workflow run and in the Pages settings.

## Customize before using for a client

Search `index.html` for the demo business details and replace them with client-approved information:

- Business name, logo/brand mark, colors, and description
- Services and service-area details
- Phone number and email address (including `tel:` and `mailto:` links)
- Calls to action and estimate/contact process
- Photos, testimonials, credentials, and business claims (only if supplied and approved by the client)
- Footer and copyright details

The sample phone number, email address, business name, and service copy are placeholders. Do not publish them as if they belong to a real business.

## Other hosting options

This is a static HTML site and can also be deployed to a static hosting provider such as Cloudflare Pages. Confirm current provider terms and limits before promising a hosting arrangement. The client should own their domain and hosting account, with access shared as needed.

## Maintenance scope

If offering a maintenance plan, define it in writing. For example, a limited plan might include one small content update per month and a periodic link/contact-form check. Exclude redesigns, new pages, copywriting, emergency work, paid third-party services, and unlimited edits unless separately quoted.

## Accessibility and quality checklist

- Check the page at mobile and desktop widths.
- Replace emoji/placeholder artwork with licensed client-provided or properly licensed images where appropriate.
- Verify all links, phone numbers, and email addresses.
- Add meaningful alt text to informative images.
- Test keyboard navigation, contrast, and page loading.
- Confirm all claims, pricing, reviews, and business details with the client before publishing.
