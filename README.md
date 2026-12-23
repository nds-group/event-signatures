# Event Signatures

Static website, hosted on GitHub Pages. There is no build step: the files in
the root of `main` are served as they are. `index.html` is currently a test page.

Use relative paths for links and assets (`assets/style.css`, not
`/assets/style.css`), so the site works both at
`https://nds-group.github.io/event-signatures/` and at the custom domain.

## Preview locally

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

## Publish

In the repository, open **Settings > Pages** and choose **Deploy from a branch**,
branch `main`, folder `/ (root)`. After that, every push to `main` is published.

## Custom domain

Replace `<name>` with the chosen subdomain, and follow this order:

1. Recommended: verify `<name>.networks.imdea.org` in the **nds-group** organization
   settings (**Pages > Add a domain**), using the TXT record GitHub provides.
   This prevents other GitHub accounts from claiming the domain.
2. In this repository, set `<name>.networks.imdea.org` in
   **Settings > Pages > Custom domain**. GitHub commits a `CNAME` file; run
   `git pull` afterwards and keep that file.
3. Ask the administrators of `networks.imdea.org` for this DNS record:

   ```
   <name>.networks.imdea.org.  CNAME  nds-group.github.io.
   ```

4. When GitHub has issued the certificate, turn on **Enforce HTTPS**.

Between steps 2 and 3 the `github.io` address redirects to a domain that does not
resolve yet, so do them close together.
