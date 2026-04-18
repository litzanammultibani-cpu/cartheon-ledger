# CARTHEON — Partners Ledger

A private two-partner money tracker for the CARTHEON jewelry house.

- Track **investments** (what each partner puts into the business)
- Track **revenue** (sales coming in)
- See **who owes whom** to equalise contributions
- **No accounts, no emails** — just open the URL

## How it works

Data is stored in your browser's local storage (`localStorage`). It's private to your device, doesn't sync anywhere, and never leaves unless you export it.

To "share" data between partners, use the **Export JSON** button (in Settings ⚙) and send the file to each other. The other side uses **Import JSON** to load it — with a choice between _replace_ (overwrites current data) or _merge_ (adds only new entries, skipping duplicate IDs).

## Using it

1. Open the URL
2. Click the gear ⚙ top-right → set both partner names (e.g. Litan, Cherif) → Save
3. Add entries:
   - **Date** — when the money moved
   - **Who paid** — which partner (or `Sale` for revenue)
   - **Amount** — EUR
   - **Category** — Inventory, Packaging, Marketing, Shipping, Website/domain, Equipment, Legal/admin, Sale, Other
   - **Description** — free text, anything useful for memory

### The Settlement card
When both partners contribute, the app computes who's ahead and how much the other owes to split 50/50.

- Litan put in €500, Cherif put in €100 → _Cherif owes Litan €200_
- Both even → _Even ✓_

## Backup

Click Settings ⚙ → **Export JSON** periodically — especially before clearing browser data or switching browsers. Store in your usual backup location (email, Drive, etc.).

## Upgrade path (when you want real sync)

If one-device + export/import becomes annoying, a real-time shared backend (Supabase free tier) can be added in ~10 min. Both partners then see every entry live on their own phones, with one shared passphrase (no per-person emails).

## Stack

- Pure HTML + CSS + JS, single file
- No build step
- Hosted on GitHub Pages
- Fonts from Google Fonts (Cormorant Garamond + Inter)
- `noindex` + `nofollow` + `no-referrer` meta tags — not indexed by search engines
