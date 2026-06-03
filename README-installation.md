# Installation notes

## 1. Adapt the files

Replace all `example.com` URLs and placeholder descriptions with your own website information.

## 2. Upload the files

Upload the public files at the root of the website:

- `/llms.txt`
- `/llms-full.txt`
- `/agent.md`
- `/site-profile.json`
- `/pages.json`
- `/articles.json`
- `/contact-intent.json`
- `/sitemap-google.xml`

## 3. Link the agent-ready page

Add a discreet footer link to a human-readable explanation page:

```html
<a href="/agent-ready.html">AI / agent info</a>
```

## 4. Submit the sitemap

Submit `https://example.com/sitemap-google.xml` in Google Search Console and other webmaster tools.

## 5. Keep files updated

When publishing a new important page or article, update:

- `sitemap-google.xml`
- `pages.json` or `articles.json`
- `llms.txt` or `llms-full.txt` when relevant
