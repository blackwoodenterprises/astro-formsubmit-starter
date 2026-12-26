# Astro + FormSubmit starter

**A static Astro landing page with a contact form that actually sends.** No server, no PHP, no API keys: the form posts to [FormSubmit](https://formsubmit.app), a hosted form backend that emails you every submission, stores it and filters spam.

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/blackwoodenterprises/astro-formsubmit-starter)
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/blackwoodenterprises/astro-formsubmit-starter)

## What's inside

- A one-page site: hero, services and a contact section, styled with plain CSS (light and dark mode)
- [`src/components/ContactForm.astro`](src/components/ContactForm.astro): a contact form with inline success and error messages
- Works without JavaScript too: the form posts normally and redirects to [`/thanks`](src/pages/thanks.astro)
- Spam protection built in: a hidden honeypot field and a time-to-submit check
- Deploys anywhere static: Netlify, Vercel, Cloudflare Pages, GitHub Pages, S3

## Get started

```sh
npm create astro@latest -- --template blackwoodenterprises/astro-formsubmit-starter
```

Or clone this repo and run `npm install`.

1. Create a free form at [formsubmit.app](https://formsubmit.app) and copy its endpoint.
2. Paste it into `FORMSUBMIT_ENDPOINT` in [`src/config.ts`](src/config.ts).
3. Set `site` in [`astro.config.mjs`](astro.config.mjs) to your production URL.
4. `npm run dev`, send a test message, then `npm run build` and deploy `dist/`.

In the form's settings on FormSubmit, add your domain to the **domain allowlist** so only your site can submit.

## Commands

| Command | Action |
| --- | --- |
| `npm run dev` | Start the dev server at `localhost:4321` |
| `npm run build` | Build the static site to `./dist/` |
| `npm run preview` | Preview the build locally |

## Learn more

- [How to add a contact form to an Astro site](https://formsubmit.app/guides/astro-contact-form)
- [Spam protection](https://formsubmit.app/docs/spam-protection) and [control fields](https://formsubmit.app/docs/control-fields) such as `_subject` and `_redirect`
- [More examples for every framework](https://github.com/blackwoodenterprises/formsubmit-examples)

FormSubmit's free plan includes 1 form and 50 submissions a month, with every integration and file uploads. [Pricing](https://formsubmit.app/pricing).

## License

MIT
