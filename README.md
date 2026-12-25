# Karya front door

A tiny static project that forwards every address to a Karya server through a tunnel. It runs no Karya code and holds no data.
Karya itself decides what a visitor may see: signed out, only the sign-in page, forms, approval links and webhooks. Search engines are told to stay away.

- **Netlify:** import this repository with the default settings (`netlify.toml` holds the forwarding rule).
- **Vercel:** import this repository with the default settings (`vercel.json` holds the forwarding rule). Remove `public/index.html` if you add one: a static home page is served before any rule.

After deploying, open Karya on the computer it runs on, go to Settings > Sign-in and security, and set **Public address** to the address of this front door.
