# House Listing Gallery

A static gallery and map of houses for sale around Jakarta and Bekasi, collected while house hunting in late 2026. It brings together five sources in one page: Threads posts, a personal shortlist, rumah123 listings, and Pinhome and Facebook Marketplace snapshots taken on request, each with photos, price, size, and location.

Live site: https://hudiyaresa.github.io/house-listing-gallery/

## Table of Contents

1. [Features](#features)
2. [Data sources](#data-sources)
3. [How the data was built](#how-the-data-was-built)
4. [Location estimates](#location-estimates)
5. [Project structure](#project-structure)
6. [Run locally](#run-locally)
7. [Notes and limitations](#notes-and-limitations)

## Features

- **Gallery**: one card per house with a photo strip, price, land and building size, bedrooms, bathrooms, certificate, notes, and a link to the original post. Click any photo to open a full-screen viewer.
- **Map**: price pins clustered by area, styled like the rumah123 map. Each popup shows a photo, the price, a short summary, and contact or source links.
- **Exact vs estimated pins**: solid pins come from the seller's own map pin. Dashed pins marked `~` are estimates (see below).
- **Cluster or housing complex**: houses inside a gated cluster or a housing complex get a badge in the title, with the estate name when the listing gives one (for example "As Salam (cluster)").
- **Carport or garage**: houses whose listing mentions a carport or a car garage get a "Carport", "Garage", or "Carport + garage" tag next to the size details.
- **One card per house**: rumah123 houses that were posted several times, by the same agent or by different agents, show up once. The other postings stay as "Listing 2", "Listing 3" links, and the notes list the locations those ads used.
- **Filters** shared by both views: free-text search, area (multi-select), price band, source (multi-select), "has photos", "cluster/complex only", "has carport/garage", and sort order.
- **Reference circles**: 3 km around the Jatiwaringin toll gate and 4 km around the Ministry of Forestry office in Senayan.
- Works on a phone, and follows the system light or dark theme.

## Data sources

| Source | What it holds | Price filter |
| --- | --- | --- |
| Threads | Listing posts plus offers left as replies under "looking for a house" threads | up to Rp 860M |
| Shortlist | Houses noted during the search (seller ads and links only, private chat removed) | up to Rp 860M, plus a few above |
| rumah123 | Listings from a daily rumah123 scraper, re-checked one by one so removed listings and auctions are left out, repeat postings merged | up to Rp 860M |
| Pinhome | Snapshots of listings posted or updated 15 to 22 November, 22 to 29 November, 29 November to 6 December, 6 to 17 December, and 17 to 19 December 2026. Older ones are kept and not re-checked | up to Rp 860M |
| Facebook | Marketplace snapshots from 19 and 20 December 2026, searched with keywords around East Jakarta (TMII, Tamini, Cipayung, Lubang Buaya, Kramat Jati, and so on) within 30 km of Jakarta, listed in the last 60 days | Rp 100M to 860M |

## How the data was built

The collection scripts are not in this repo because they run against my own accounts and private chats. In short:

1. **Threads**: every shared post was reopened with Playwright to get the full text and all replies, including nested ones. Reply pages arrive from GraphQL as `text/javascript`, so every `/graphql` response is parsed, not only JSON ones.
2. **Extraction**: regular expressions pull price, land and building size, bedrooms, bathrooms, floors, certificate, and phone numbers. The price is the number closest to words like *harga*, *jual*, or *cash*; numbers after *cicilan*, *DP*, *pasaran*, or *diskon* are ignored. Emoji digits and prices written in words were fixed by hand.
3. **Gaps**: listing photos were run through Windows OCR, and seller bios were checked for WhatsApp links.
4. **Cluster or complex**: a house counts as inside a cluster when the text says *cluster*, *klaster*, *one gate*, or *townhouse*, and inside a housing complex for *komplek*, *perumahan*, *perum*, *perumnas*, *regency*, or *residence*, or when it mentions an estate fee (IPL) or 24-hour security. Mentions that only give directions ("near perumahan X") or deny it ("bukan cluster") are skipped. rumah123 listings also use the site's own "One Gate System" and "Komplek Perumahan" tags.
5. **Carport or garage**: a house counts as having one when the text mentions *carport* or *garasi*. Mentions that deny it ("tanpa carport", "non carport", "garasi: tidak ada"), that are for motorbikes only ("garasi motor"), or that only say one could be built ("bisa dibuat carport") are skipped. When the text says nothing, the carport and garage fields on rumah123 and Pinhome are used. Parking mentions ("bisa parkir 2 mobil") are not counted, because they often mean the street or a shared lot.
6. **rumah123**: listings up to Rp 860M were opened one by one (1.5 s apart) for the full description, photos, and seller pin. A 404 means the listing was removed, and it is dropped. Photos load straight from the rumah123 CDN.
7. **Pinhome**: search pages sorted by last update were read back to 7 days (plain HTML only, as the site's robots.txt asks), then each listing page in Jakarta, Bekasi, and Depok for its pin, description, and specs. Agent contact details on those pages were not kept. Agent pins are shown as estimates, because three of the ten I checked were 2 km or more off. Photos load from the Pinhome CDN.
8. **Repeat postings**: two rumah123 listings count as the same house when the agent, price, land size, and building size all match and the photos or text match too, or when they share a near-identical photo (64-bit dHash, at most 6 bits apart) with the same land size and a price within 10%. A photo shared by listings of many different sizes is treated as an agent logo or brochure and ignored. The card keeps the posting with the most photos.
9. **Facebook Marketplace**: the search results for 18 keywords were read from the page's own JSON, filtered to houses for sale (no rentals, land, or shops), and each listing was opened once for the description, photos, and map point. Sellers often repost the same house, so postings with the same seller, title, and price, or the same seller, price, land size, and building size, are one card. So are ads from different agents that share the price and the same opening text, since agents often copy one developer template. The note says how many times the house was posted. Seller names are not kept. Facebook photo links expire, so up to three photos per house are stored here.
10. **Page**: one static `index.html` with the data embedded, [Leaflet](https://leafletjs.com/) with markercluster for the map, and Esri basemaps.

## Location estimates

Only some rumah123 listings carry a precise seller pin. Pinhome pins are always treated as estimates. Facebook Marketplace rounds its map point to roughly 500 m and it can be the seller's location, so those pins are estimates too: when the listing names an area more than 3 km from the point, the area's centre is used instead. For everything else, the pin is an estimate, in this order:

1. The centre of the kelurahan, computed as the median of thousands of rumah123 pins in that area
2. A short hand-made list of areas that rumah123 rarely covers (Condet, Kranji, Kalisari, and so on)
3. Geocoding the address text with Nominatim
4. The city centre, as a last resort

Some agents post one house under several districts so it shows up in more searches, for example a house in Depok listed under Kuningan or Mampang in South Jakarta. So the listing text is checked too: the "Lokasi" or "Alamat" line in the description and "di <area>" in the title. Distance hints such as "near the Jatiasih toll gate" or "5 minutes to Depok station" are ignored. If none of those places matches the ad's location and the first one is more than 3 km away (5 km when the seller set a precise pin), the place from the text is used, and the card notes what the ad said.

The automatic check misses some of these, for example when the ad's district is also mentioned somewhere in the text. Listings read by hand are corrected from a list kept with the gallery script, and Pinhome listings get the same treatment, since the agent's area there can be just as wrong. As of 17 December 2026 that covers about 150 rumah123 and 30 Pinhome listings, plus anything that matches the reposted text. Repeated text from an agent who reposts the same house is matched too, so new reposts land in the right place.

Estimated pins get a small fixed offset so houses in the same area do not sit on top of each other. The popup always says how the location was found.

## Project structure

```
house-listing-gallery/
├── index.html        # gallery + map, data embedded
├── assets/
│   ├── thumbs/       # 520 px thumbnails
│   └── photos/       # 1280 px photos for the full-screen viewer
└── .nojekyll
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Then go to http://localhost:8000. The map tiles and rumah123 photos need an internet connection.

## Notes and limitations

- Listing text is shown as posted, in Indonesian.
- Prices and sizes come from the posts and were not verified with sellers.
- Photos belong to the people who posted them.
- This is a snapshot from November and December 2026. Listings may have sold since then.
