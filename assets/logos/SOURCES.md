# Brand logo sources

Logos for the "brands we stock" strip on the dark homepage. All were fetched on 2026-12-09 with plain read-only GETs.
Files are byte-for-byte copies of the source unless the notes say otherwise. No logo artwork was redrawn, recoloured or cropped.

On the site they are shown white with `filter: brightness(0) invert(1)` on `#06080D`. All 10 below stay readable that way (checked on the contact sheet).

| # | Brand | File | Source URL | Format | Notes |
|---|-------|------|------------|--------|-------|
| 1 | Shimano | `shimano.svg` | https://upload.wikimedia.org/wikipedia/commons/2/22/Shimano.svg (file page: https://commons.wikimedia.org/wiki/File:Shimano.svg) | SVG, viewBox 800x107 | Wikimedia Commons, marked public domain. Plain blue (#0066B3) SHIMANO wordmark, traced in CorelDRAW by a Commons contributor. fish.shimano.com and shimano.com return 403 (Akamai) to scripted requests, so the official header logo could not be fetched. Commons also has `Shimano_logo.svg`, the 100th-anniversary version with colour stripes under the wordmark. It was not used because it is a lockup. |
| 2 | Daiwa | `daiwa.svg` | https://www.daiwa.com/-/media/Project/globeride/daiwa_com_global/image/dvec.svg (header of https://www.daiwa.com/global/) | SVG, viewBox 50.5x24 | Official D-Vec symbol in black (default fill). This mark on its own is the header logo on every official Daiwa site checked: global, Japan, Southeast Asia, Australia and US. No official "DAIWA" wordmark file was found. |
| 3 | Savage Gear | `savage-gear.svg` | Inline `<svg class="icon--site-logo">` in the header of https://www.savagegear.com/ (www.savage-gear.com redirects there) | SVG, viewBox 386x77 | Inline SVG saved exactly as served. White wordmark, orange (#F39200) tagline and mouth mark. Includes the tagline "it's a savage world". It is the only logo on the official site. No plain wordmark was found there, and there is none on Commons. |
| 4 | Pelagic | `pelagic.svg` | Inline header `<svg>` on https://pelagicgear.com/ (served as /en-ae) | SVG, viewBox 102x48 | Stacked logo: PELAGIC wordmark over the red "P" box and blue marlin box. The P and marlin are real transparent knock-outs, so they read correctly in white. Wordmark is near-black (#0E080A) for a white header, so on dark it needs the filter. Only the root tag was normalised so the inline SVG works as a standalone XML file: `viewbox`→`viewBox`, `clippath`→`clipPath`, and `aria-hidden`, `focusable` and the inline `style` were removed. Paths and colours are unchanged. The footer file https://pelagicgear.com/cdn/shop/files/pelagic-logo.svg was rejected because its P and marlin are white fills, which merge into a solid block in white. |
| 5 | Salt Life | `salt-life.png` | https://saltlife.com/cdn/shop/files/salt_life-logo.png?v=1734561978 (header of https://saltlife.com/) | PNG RGBA, 1500x463 | Black brush-script wordmark on a transparent background. 77% of pixels are fully transparent and all corners are transparent. No SVG on the site. |
| 6 | Avet Reels | `avet-reels.png` | https://www.avetreels.net/wp-content/uploads/2021/05/avet_logo.png (avetreels.com redirects to avetreels.net) | PNG RGBA, 476x61 | White "AVET REELS" logo on transparent. The header uses `avet_logo-1.png`, which is only 356 px wide. This file is the 476 px upload in the same WordPress uploads folder; I found it by removing the `-1` suffix. It is the same artwork. "REELS" is part of the brand lockup. |
| 7 | CB One | `cb-one.png` | https://cb-one.co.jp/wp-content/uploads/2023/06/cbone-logo.webp (header `custom-logo` on https://cb-one.co.jp/) | PNG RGBA, 426x119 | The site serves only WebP, so the file was converted from WebP to PNG losslessly; the pixels are verified identical to the decoded WebP. Red italic CB ONE with the line "SALTWATER FISHING PRODUCTS" underneath. That line is part of the only logo on the site. |
| 8 | DUO | `duo.svg` | https://www.duo-inc.co.jp/svg/duo-logo.svg (the page loads it through `/_ipx/_/svg/duo-logo.svg`; footer of https://www.duo-inc.co.jp/) | SVG, viewBox 250x45 | Official white version made for dark backgrounds, with a red dot in "NIPPON". The site header uses `duo-logo-black.svg`, which has the same artwork in black. The lockup is "DUO International / NIPPON QUALITY", and the site has no standalone "DUO" wordmark. |
| 9 | Strategic Angler | `strategic-angler.png` | https://strategicangler.com/wp-content/uploads/2020/02/logo.png (header of https://strategicangler.com/) | PNG RGBA, 470x128 | Navy script wordmark with "CUSTOM LURES" and a tuna illustration, on transparent. It is the only logo on the site. In white the fine script is legible but thin at small sizes, so give it some height in the strip. |
| 10 | Vanfook | `vanfook.svg` | https://vanfook.co.jp/assets/img/top/logo_vanfook_white.svg (homepage hero logo, set in `wp_bundle.css`) | SVG, viewBox 144.8x16 | Official white VANFOOK wordmark on transparent. |

## Skipped

| Brand | Reason |
|-------|--------|
| Temple Reef | templereef.com redirects to a retailer page (https://johnnyjigs.com/pages/temple-reef-collection) that has only photo banners and product shots. There is no standalone logo file. |
| Zerek | The official logo https://www.zerek-inv.com/cdn/shop/files/ZEREK-01.png (2362x945, transparent) was downloaded but dropped after the contact-sheet check. In white, the round eye/Z emblem becomes a plain solid disc, though the ZEREK wordmark stays legible. |
| Carpenter | The official site http://www.carpenter.ne.jp/ only has `Images/logo.gif`, which is 162x79 with no transparency. |
| Native Works | No official website could be identified for this brand name. |
| Bushido | The name is ambiguous, and no official tackle-brand website could be identified. |
| Yasi | No official website could be identified for this brand name. |
