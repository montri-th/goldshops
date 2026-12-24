# Verification record — release 0.1.0 (2026-12-24)

## Automated

- `npm test`: 129 pass, 0 fail (run 2026-12-24 on the generated repository).
- `check-new-demo.mjs` of the demo hub: every check passes (files, shell, discovery, languages, versions, identity, trend, trend-files, hygiene, budget).
- Data: the count of the page's default cohort (2,944) equals the rows of the export that pass the count rule and name a province; the export's SHA-256 is `a8a9e9ad53aeb8b39f6ac8b6e3067d76c9813593db8db18332645e76d9d09752`.

## Rendered locally

Rendered on 2026-12-24 from the files of this release in headless Chromium (Playwright). The basemap's tile host cannot be reached from the build machine, so the base map was blank and only the page's own layers drew.

| View | Ready after |
|---|---|
| Thai, light theme, 1440 × 900 | 1.0 s |
| English, dark theme, 1440 × 900 | 0.8 s |
| Thai, light theme, 393 × 740 | 0.9 s |
| English, dark theme, 393 × 740 | 0.9 s |
| Thai, Bangkok opened by its address (`?at=BKK`), 1440 × 900 | 0.8 s |

- In all five views the page became ready (slowest 1.0 s) with no console error, no failed request for one of its own files, no sideways scroll, no clipped text, no text smaller than 12 px and no notice of a missing file; the map canvas and the area context chart were on the page.
- English pages: `window.__citymeterI18n.missing` was empty. Neighbourhood names stay Thai on the English page (the central neighbourhood registry has no English names); the language link reads “ไทย”.
- The first finding of the Thai overview read: “ข้อค้นพบแรก 1% ของแบรนด์อยู่ใน 3 ย่านนี้ หอนาฬิกา–ไนท์บาซาร์เชียงราย · ย่านบางกะปิ (แกนการค้าลาดพร้าว) · ตลาดโคยกี๊–ริมแม่กลอง 25 จาก 2,053 แบรนด์ · 29 จาก 2,944 สาขา แบรนด์เฉพาะย่านมากที่สุด: หอนาฬิกา–ไนท์บาซาร์เชียงราย 11/11 ดูท”.
- Not covered by this local render: the base map, 3D buildings and map labels (they need the tile host), touch gestures, and browsers other than Chromium.

## Live

Not recorded here yet: the byte check against the live page and the walk of the live page are written into this file after the release is published.

## Not checked

- Whether each outlet is open today (no field visit).
- Browsers other than Chromium.
- The English names of brands and shops (they stay as their sources write them).
