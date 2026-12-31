# Michael Portfolio — Live website wording + security headers

Upload **index.html** and **vercel.json** together to the `michael-portfolio`
GitHub repository (Add file → Upload files), then click the green
**Commit changes** once. Vercel redeploys automatically.

What changed:
- Thread & Throne now reads **Live website** (was "Concept project"), with
  the store/checkout/fittings/admin-dashboard description and a
  "Visit the live website" link. Nothing else on the page changed.
- `vercel.json` adds security headers on every route:
  Content-Security-Policy, X-Frame-Options: DENY,
  X-Content-Type-Options: nosniff,
  Referrer-Policy: strict-origin-when-cross-origin, and
  Permissions-Policy denying camera/microphone/geolocation.
  The CSP allows exactly what this single-file page uses: its inline
  script/styles, Google Fonts, and the embedded portrait image.

After upload, confirm at https://michael-portfolio-nine-phi.vercel.app
that Thread & Throne shows "Live website" and the page, portrait and
WhatsApp/email links still work.
