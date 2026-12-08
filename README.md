# Cardaura card offers feed

Bank and card-network offers read twice a day from the **public** offer pages of Indian travel sites
(Cleartrip, Yatra, Goibibo, ixigo, EaseMyTrip, MakeMyTrip) and dining apps (Swiggy Dineout, District,
EazyDiner, magicpin), plus jewellery card offers and the per-gram gold rates some jewellers print on their sites. The Cardaura app downloads these files to show card offers without reading every
site from the phone. No sign-in is used and no personal data is collected or published.

Fifteen banks' own offer pages (Axis, HDFC, SBI Card, Kotak, HSBC, BOBCARD, ICICI, IndusInd, RBL, PNB,
American Express, YES, IDFC FIRST, AU and Federal Bank) are read for every one of the merchants the app collects — the
quick-commerce and grocery apps, the dining apps and restaurant chains, the shopping stores and the jewellers.
The list lives in the app repo (`Merchants` in `CreditCardManager/Models/FlightOfferModels.swift`); adding a
merchant there is all it takes for the job to start reading that brand's offers from every bank.

Served by GitHub Pages from `docs/`:

```
https://creditcardmanagerapp-creator.github.io/cardaura-offers/v1/flight.json
https://creditcardmanagerapp-creator.github.io/cardaura-offers/v1/hotel.json
https://creditcardmanagerapp-creator.github.io/cardaura-offers/v1/dining.json
https://creditcardmanagerapp-creator.github.io/cardaura-offers/v1/jewellery.json
https://creditcardmanagerapp-creator.github.io/cardaura-offers/v1/goldrate.json
https://creditcardmanagerapp-creator.github.io/cardaura-offers/v1/manifest.json
```

## Format (schema 1)

```json
{
  "schema": 1,
  "product": "dining",
  "generatedAt": "2026-12-03T01:34:10Z",
  "sites": {
    "district": {
      "status": "ok",
      "readAt": "2026-12-03T01:34:12Z",
      "summary": "38 payment offers, 28 card offers",
      "stale": true,
      "error": "…",
      "offers": [{ "id": "…", "site": "district", "title": "…", "percent": 10, "maxDiscount": 1200,
                   "minBooking": 2500, "bankName": "kotak", "cardType": "debit", "cardKeywords": ["privy", "black"] }]
    }
  }
}
```

- `status: failed` means the site couldn't be read; the app reads that site itself.
- `stale: true` means the latest read failed or looked wrong (under 20% of the previous count), so the
  previous offers (at most 72 hours old, see `readAt`) were kept.

## Gold rates (`goldrate.json`)

```json
{ "schema": 1, "generatedAt": "…", "rates": [
  { "jeweller": "Khazana", "perGram22": 11655, "perGram24": 12716, "url": "https://…", "readAt": "…" } ] }
```

Prices are what each jeweller's page shows by default (they vary by city), before making charges and GST. Only
pages that answer a plain request are read. With three or more, a 22K price over 15% from the middle one is left
out. A failed read keeps the previous rate for up to 72 hours (see `readAt`). In `--products`, `goldrate` turns
this file on.

## How it runs

`.github/workflows/offers.yml` runs at 06:47 and 18:47 IST on a macOS runner. It builds the reader from
the app repo's own parsers (`Tools/OffersFeed/build.sh`), checked out with the read-only deploy key in
the `APP_REPO_DEPLOY_KEY` secret, and commits the new `docs/v1/`. Run it by hand from the Actions tab
(**Run workflow**), optionally for a few sites only.

Offers change often and the sites' own terms apply; always confirm on the site before booking or paying.
