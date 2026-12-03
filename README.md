# shopify-test-app

Test app for authorized bug bounty research on the owner's own Shopify dev stores
(`bounty-test-store-mi17llsr` and `bounty-test-store-2-qxp2cq32`). No real
functionality, no secrets.

## What this is

A minimal test harness for the Shopify bug bounty program (HackerOne), used only
against the owner's own development stores:

- `index.html` — an embedded app page. It loads Shopify App Bridge from the
  official CDN, reads `?shop=` and `?host=` from the URL, creates an App Bridge
  app instance with the PUBLIC client_id (a public API key by design, safe to
  embed), and logs every incoming `postMessage` (origin, type, data) into a
  visible log on the page.
- `sender.html` — a foreign-origin test page. It opens the owner's own store
  admin in a new window and sends only harmless test payloads (plain text and
  navigation to the store's own home URL). No `javascript:` or `data:` URLs, no
  credential access, no exploit payloads.

## What this is not

- Not a real app. It does nothing useful for any merchant.
- No secrets, tokens, or credentials of any kind are stored here. The only
  identifier embedded is the public App Bridge `apiKey`, which is public by
  design.

## Live pages

- https://mirzasnowy.github.io/shopify-test-app/
- https://mirzasnowy.github.io/shopify-test-app/sender.html
