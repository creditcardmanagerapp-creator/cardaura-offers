# Cardaura card offers feed

Bank and card-network offers read twice a day from the **public** offer pages of Indian travel sites
(Cleartrip, Yatra, Goibibo, ixigo, EaseMyTrip, MakeMyTrip) and dining apps (Swiggy Dineout, District,
EazyDiner, magicpin). The Cardaura app downloads these files to show card offers without reading every
site from the phone. No sign-in is used and no personal data is collected or published.

Served by GitHub Pages from `docs/`:

```
https://creditcardmanagerapp-creator.github.io/cardaura-offers/v1/flight.json
https://creditcardmanagerapp-creator.github.io/cardaura-offers/v1/hotel.json
https://creditcardmanagerapp-creator.github.io/cardaura-offers/v1/dining.json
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

## How it runs

`.github/workflows/offers.yml` runs at 07:00 and 19:00 IST on a macOS runner. It builds the reader from
the app repo's own parsers (`Tools/OffersFeed/build.sh`), checked out with the read-only deploy key in
the `APP_REPO_DEPLOY_KEY` secret, and commits the new `docs/v1/`. Run it by hand from the Actions tab
(**Run workflow**), optionally for a few sites only.

Offers change often and the sites' own terms apply; always confirm on the site before booking or paying.
