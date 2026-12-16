# Mikketa shop list: sources and limits

Research date: 2026-12-16 (JST). File: `shops.json` (2,114 shops in Japan). Built by `build.py` from the raw downloads in `raw/`.
Nothing has been uploaded to GitHub, deployed, or added to the Mikketa site.

## Rules followed
- Every shop comes from a store list published by the chain itself (Manga Souko: see note below). No shop was guessed or added from memory.
- `name_en` is not set for any shop. None of these sources gives official English names for individual stores. The chains' own Latin-letter brand names (HARD OFF, OFF HOUSE, HOBBY OFF, BOOKOFF, ...) appear only in the `brand` and `chain` fields.
- `lat`/`lng` are included only where the source itself provides them. `coord_source` says where each came from. Nothing was geocoded.
- `prefecture`, `city` and `district` (the ward of a designated city, e.g. 札幌市 中央区) were split from the address text. For Book Off the store search data's own prefecture and city fields were used. Tokyo's 23 wards are given as the `city`. Where an address leaves out the prefecture (a few Treasure Factory entries such as 大阪市…), the prefecture comes from the designated-city name, and `prefecture_derived_from_city: true` marks it.

## Sources by chain

| Chain | Shops | Coordinates | Source |
|---|---|---|---|
| BOOKOFF (ブックオフ group: BOOKOFF, BOOKOFF PLUS, BOOKOFF SUPER BAZAAR, Rehello, aidect, Japan TCG Center, B・STYLE, from・B, BINGO, etc.) | 760 | all 760 | Official store search on https://www.bookoff.co.jp/shop/. The page loads its results from https://as.blue.asp.appirits.com/bookoff2/search.json, which has the address, prefecture, city and lat/lon. Of 778 entries, 18 were left out: 12 marked 【閉店】 (closed) and 6 あそビバ (indoor play spaces, not shops). |
| Hard Off group (HARD OFF, OFF HOUSE, HOBBY OFF, MODE OFF, GARAGE OFF, LIQUOR OFF, HARD OFF 工具館, Outdoor) | 1,054 | all 1,054 | The official sitemap https://www.hardoff.co.jp/wp-sitemap-shop-1.xml lists 1,149 store pages, and every page was read. Coordinates come from each official page's "Google Mapを開く" link (maps?q=lat,lng). 28 overseas stores (USA, Taiwan, Thailand, Cambodia) were left out. 67 BOOKOFF franchise stores run by Hard Off were dropped because they were already in the Book Off list (same store within 200 m). |
| Treasure Factory group (トレジャーファクトリー総合, ファッションリユース (TF Style), 古着のアウトレット, SPORTS&OUTDOOR, ハイブランドリユース, 楽器, アニメ, etc.) | 270 | 264 (6 have none in the source) | Official store search https://www.treasure-f.com/shop/search/. This page lists all 270 stores, and its embedded map marker data has lat/lng. Only the 総合 (general) stores have "トレジャーファクトリー" in `name_ja`. For the other sub-brands the source lists only the branch name (e.g. 青葉台店), so `brand` holds the type label the page shows. |
| Manga Souko (マンガ倉庫) | 30 | none | Manga Souko is run by separate regional franchise groups and has no single chain website. The list comes from https://otakarahakken.group/stores_tag/mangasouko/ (倉庫系グループポータル, the groups' shared portal, 4 pages, 30 stores), with each store page read for its address. These were cross-checked against the group sites https://mangasouko-pr.com/fukuoka/, https://mangasouko-nagasaki.com/アクセス, https://mangasouko-takeo.com/アクセス, https://mangasouko-kagoshima.com/access/, https://mangasouko-miyazaki.net/access/, https://www.mangasouko-okinawa.com/ and https://www.mangasouko.jp/ (Oita). Correction: the portal gives 佐々店 the same address as 広田店, so the Nagasaki group site's address is used instead (noted in the record). No coordinates are published. |

Total: 2,114 shops, 2,078 with coordinates (Manga Souko 30 and Treasure Factory 6 have none).

## "Hole Off" / "Home Off"
No Japanese second-hand chain called "Home Off" (ホームオフ) or "Hole Off" was found. A web search for ホームオフ リサイクルショップ returns only Hard Off's OFF HOUSE (オフハウス) page. OFF HOUSE, the Hard Off group's household goods, clothing and furniture recycle shops, is the closest real chain and is included (341 stores). HOBBY OFF (204) is also included as part of the Hard Off group.

## Terms of use (limits on reuse)
- **BOOKOFF**: https://www.bookoff.co.jp/site/term.html says copyright in the site's information and content belongs to the company, and copying or reuse ("転用、複製") beyond private use or what the law explicitly allows is prohibited without prior written consent. Plain facts like store names and addresses are generally not copyrightable, but republishing the list as a dataset (for example in a public GitHub repo) is a gray area under these terms. Asking Book Off is the safe route.
- **Treasure Factory**: terms at https://www.treasurefactory.co.jp/others/terms.html. Its text had no reuse clause that could be extracted. Not reviewed in depth.
- **Hard Off**: no site terms page was found at the usual paths. Not reviewed. robots.txt allows /shop/.
- **Manga Souko**: no terms found on the portal or group sites.
- General: this data is factual (names, addresses, coordinates). Even so, before publishing it in a public repo, it is safer to keep a source link per shop (done: `source_url`), not copy photos or descriptions (none were copied), and refresh it from the sources instead of treating it as our own content. Store lists change often (openings and closures).

## Gaps / not done
- **2nd STREET (セカンドストリート, ~986 stores in Japan, the biggest used-clothing chain)**: https://www.2ndstreet.jp/shop returned HTTP 403 to direct requests (Akamai). The store pages per prefecture were not collected.
- **Not yet researched**: other well-known chains such as Kindal (カインドオル), WEGO used-clothing stores, ECO TOWN/エコリング, Book Market / 古本市場, 万代書店, 駿河屋, 買取王国, ジャンブルストア, RAGTAG, Kinji, Don Don Down on Wednesday, 開放倉庫/おたちゅう (same portal as Manga Souko), and independent used-book, antique and flea-market shops.
- Manga Souko stores that are not on the portal (for example 八代店 in Kumamoto appears in third-party listings) were not added, because they could not be confirmed on an official page.
- Treasure Factory: 6 stores have no coordinates in the source.
- No coordinates were derived by geocoding. If wanted, the 36 shops without coordinates could be geocoded later and marked as derived.

## Counts by prefecture
| Prefecture | BOOKOFF | Hard Off group | Treasure Factory | Manga Souko | Total |
|---|---|---|---|---|---|
| 東京都 | 102 | 88 | 82 | 0 | 272 |
| 埼玉県 | 42 | 106 | 40 | 0 | 188 |
| 神奈川県 | 68 | 60 | 31 | 0 | 159 |
| 千葉県 | 46 | 69 | 27 | 0 | 142 |
| 北海道 | 37 | 74 | 0 | 0 | 111 |
| 愛知県 | 45 | 46 | 18 | 0 | 109 |
| 新潟県 | 25 | 67 | 0 | 0 | 92 |
| 大阪府 | 29 | 40 | 22 | 0 | 91 |
| 福岡県 | 30 | 27 | 6 | 9 | 72 |
| 静岡県 | 26 | 36 | 7 | 0 | 69 |
| 兵庫県 | 19 | 32 | 6 | 0 | 57 |
| 栃木県 | 18 | 31 | 4 | 0 | 53 |
| 茨城県 | 16 | 21 | 4 | 0 | 41 |
| 宮城県 | 13 | 24 | 3 | 0 | 40 |
| 長野県 | 21 | 18 | 0 | 0 | 39 |
| 群馬県 | 9 | 18 | 9 | 0 | 36 |
| 福島県 | 11 | 17 | 5 | 0 | 33 |
| 三重県 | 8 | 19 | 0 | 0 | 27 |
| 愛媛県 | 8 | 18 | 0 | 0 | 26 |
| 広島県 | 11 | 14 | 0 | 0 | 25 |
| 京都府 | 12 | 10 | 1 | 0 | 23 |
| 山形県 | 8 | 14 | 0 | 0 | 22 |
| 岐阜県 | 9 | 12 | 1 | 0 | 22 |
| 沖縄県 | 11 | 7 | 0 | 4 | 22 |
| 山梨県 | 6 | 15 | 0 | 0 | 21 |
| 山口県 | 6 | 14 | 0 | 1 | 21 |
| 長崎県 | 4 | 13 | 0 | 4 | 21 |
| 鹿児島県 | 8 | 9 | 0 | 3 | 20 |
| 青森県 | 6 | 13 | 0 | 0 | 19 |
| 熊本県 | 9 | 10 | 0 | 0 | 19 |
| 滋賀県 | 9 | 5 | 2 | 0 | 16 |
| 宮崎県 | 6 | 6 | 0 | 4 | 16 |
| 富山県 | 4 | 10 | 0 | 1 | 15 |
| 岡山県 | 8 | 6 | 1 | 0 | 15 |
| 徳島県 | 7 | 8 | 0 | 0 | 15 |
| 大分県 | 6 | 7 | 0 | 2 | 15 |
| 秋田県 | 6 | 8 | 0 | 0 | 14 |
| 香川県 | 7 | 7 | 0 | 0 | 14 |
| 石川県 | 5 | 8 | 0 | 0 | 13 |
| 福井県 | 6 | 7 | 0 | 0 | 13 |
| 佐賀県 | 6 | 5 | 1 | 1 | 13 |
| 岩手県 | 4 | 8 | 0 | 0 | 12 |
| 奈良県 | 7 | 5 | 0 | 0 | 12 |
| 和歌山県 | 3 | 7 | 0 | 1 | 11 |
| 鳥取県 | 4 | 7 | 0 | 0 | 11 |
| 島根県 | 5 | 5 | 0 | 0 | 10 |
| 高知県 | 4 | 3 | 0 | 0 | 7 |

## Record format (shops.json)
`{ id, name_ja, chain, brand, address, postal_code, prefecture, city, district?, lat?, lng?, coord_source?, source_url, note?, prefecture_derived_from_city? }`
