# Third-party filter lists

The ad and tracker blocker is built from the community filter lists below. They are downloaded by `npm run fetch`, converted by `npm run build`,
and the results ship in `extension/rulesets/*.json` and `extension/generated/{cosmetic.json,scriptlets.txt,popups.json}`. The raw lists are not committed (`blocklists/cache/` is gitignored).
Exact fetch dates and SHA-256 hashes of what went into the current build are in `extension/generated/meta.json`.

The conversion changes the format only (ABP/uBO filter syntax to Chrome declarativeNetRequest rules and CSS selectors); some rules are dropped, none are added
except our own small sets (`youtube_ads`, `clean_urls`), which are not derived from any list.

The `phishing` ruleset is built from the two domain lists with kind `domains` below (hosts only; IPs, paths, big sites, brand domains and shared-hosting roots are dropped,
the rest is capped, see `extension/generated/meta.json`). Only licences that allow commercial use, and only sources that need no key, are used.

The `cname` ruleset holds names from AdGuard's cname-trackers: those of sites among the first million of the Tranco list (https://tranco-list.eu, used to choose, not shipped)
that no other list blocks, without the names AdGuard excludes from its own filters.

## easylist

- Source: https://easylist.to/easylist/easylist.txt
- Project: https://easylist.to/
- Licence: GPL-3.0-or-later OR CC-BY-SA-3.0 (https://easylist.to/pages/licence.html)
- Feeds ruleset: `easylist`
- Last fetched: 2026-11-30T22:28:22.488Z, list version 202611302223
- SHA-256: 84dcd73c72f068911750f32e65c64f0736618fb9fd0d54497e7b9d49fbe4eea1

EasyList and EasyPrivacy are dual-licensed under the GNU GPL v3 or later and CC BY-SA 3.0 (the Creative Commons Attribution-ShareAlike licence). We use them under CC BY-SA 3.0: the derived DNR rulesets and cosmetic data keep the same ShareAlike terms and must carry this attribution.

## easyprivacy

- Source: https://easylist.to/easylist/easyprivacy.txt
- Project: https://easylist.to/
- Licence: GPL-3.0-or-later OR CC-BY-SA-3.0 (https://easylist.to/pages/licence.html)
- Feeds ruleset: `easyprivacy`
- Last fetched: 2026-11-30T22:28:22.797Z, list version 202611302226
- SHA-256: c6f4ab2ded647b3ce68ac5f02e9bc340ed47a8b11a4e3cf7ad3e5d94ed89472d

## ru_adlist

- Source: https://easylist-downloads.adblockplus.org/advblock.txt
- Project: https://forums.lanik.us/viewforum.php?f=102
- Licence: CC-BY-3.0 (https://creativecommons.org/licenses/by/3.0/)
- Feeds ruleset: `ru_adlist`
- Last fetched: 2026-11-30T22:28:23.095Z, list version 202611302212
- SHA-256: cdcf90f303fb6cd6e23ca36d4de9a78562bc54536cd9246cad297de0ea24acee

Licensed under CC BY 3.0 (Creative Commons Attribution). The derived rulesets and cosmetic data must carry this attribution.

## ru_adlist_counters

- Source: https://easylist-downloads.adblockplus.org/cntblock.txt
- Project: https://forums.lanik.us/viewforum.php?f=102
- Licence: CC-BY-3.0 (https://creativecommons.org/licenses/by/3.0/)
- Feeds ruleset: `ru_adlist`
- Last fetched: 2026-11-30T22:28:23.203Z, list version 202611302212
- SHA-256: f764f2109fd549fe8edb579d473eb0607a91ee478087d0f9c1dc4464a8f7cc67

## easylist_cookie

- Source: https://secure.fanboy.co.nz/easylist-cookie.txt
- Project: https://easylist.to/
- Licence: CC-BY-3.0 (https://creativecommons.org/licenses/by/3.0/)
- Feeds ruleset: `cookies`
- Last fetched: 2026-11-30T22:28:23.480Z
- SHA-256: 2951f04c7fdae2e8921c2083629787392e99aa98e9d1c26d00329318e7e01cb4

## ubo_filters

- Source: https://ublockorigin.github.io/uAssets/filters/filters.min.txt
- Project: https://github.com/uBlockOrigin/uAssets
- Licence: GPL-3.0 (https://github.com/uBlockOrigin/uAssets/blob/master/LICENSE)
- Feeds ruleset: `ubo`
- Last fetched: 2026-11-30T22:28:23.906Z
- SHA-256: bad76db1b73f1f10ae66f2be1a7a765ca2d4ac4fcd7d1f727049a42bc7f09583

GNU GPL v3. The filter data derived from these lists stays under the GPL v3; the source lists are public at the addresses above and the converter only changes their format. The browser's own code is not derived from them.

## ubo_unbreak

- Source: https://ublockorigin.github.io/uAssets/filters/unbreak.min.txt
- Project: https://github.com/uBlockOrigin/uAssets
- Licence: GPL-3.0 (https://github.com/uBlockOrigin/uAssets/blob/master/LICENSE)
- Feeds ruleset: `ubo`
- Last fetched: 2026-11-30T22:28:23.970Z
- SHA-256: 958ef8e4f4a2efed1cdfa9a4876b4137e2829488a29e1da3dbfa916c05b76599

## ubo_quick_fixes

- Source: https://ublockorigin.github.io/uAssets/filters/quick-fixes.min.txt
- Project: https://github.com/uBlockOrigin/uAssets
- Licence: GPL-3.0 (https://github.com/uBlockOrigin/uAssets/blob/master/LICENSE)
- Feeds ruleset: `ubo`
- Last fetched: 2026-11-30T22:28:24.022Z
- SHA-256: f41b382b3b1fb621f325cdee97d8102de734f63d2b10492a049aad741360a704

## adguard_ru

- Source: https://filters.adtidy.org/extension/ublock/filters/1.txt
- Project: https://github.com/AdguardTeam/AdguardFilters
- Licence: GPL-3.0 (https://github.com/AdguardTeam/AdguardFilters/blob/master/LICENSE)
- Feeds ruleset: `adguard`
- Last fetched: 2026-11-30T22:28:25.430Z, list version 2.1.9 build 90
- SHA-256: d51f460eea805a9857c833e35d6b97d09946859897e6f0825ddc142395af42fe

## adguard_base

- Source: https://filters.adtidy.org/extension/ublock/filters/2_without_easylist.txt
- Project: https://github.com/AdguardTeam/AdguardFilters
- Licence: GPL-3.0 (https://github.com/AdguardTeam/AdguardFilters/blob/master/LICENSE)
- Feeds ruleset: `adguard`
- Last fetched: 2026-11-30T22:28:27.840Z, list version 2.5.8 build 29
- SHA-256: 7c2e8d5d7ed4d9a40fddec1b8642a841c6d4f8688804534db8808bd5d1c76e18

## adguard_mobile

- Source: https://filters.adtidy.org/extension/ublock/filters/11.txt
- Project: https://github.com/AdguardTeam/AdguardFilters
- Licence: GPL-3.0 (https://github.com/AdguardTeam/AdguardFilters/blob/master/LICENSE)
- Feeds ruleset: `adguard`
- Last fetched: 2026-11-30T22:28:29.071Z, list version 2.0.73 build 75
- SHA-256: 643d3429f2296ce1d893b4cf5ccbf43c31f4e494145f627cb674059cbf35eecd

## urlhaus_domains

- Source: https://malware-filter.gitlab.io/malware-filter/urlhaus-filter-domains-online.txt
- Project: https://gitlab.com/malware-filter/urlhaus-filter
- Licence: CC0-1.0 (https://creativecommons.org/publicdomain/zero/1.0/)
- Feeds ruleset: `phishing`
- Last fetched: 2026-11-30T22:28:29.894Z
- SHA-256: 3bc12d67fa657de2192a283322868d6afd9cfa8c58ba03f426285d8d6a6f85df

Public domain dedication (CC0 1.0): no conditions. Listed for provenance.

## phishing_database

- Source: https://raw.githubusercontent.com/Phishing-Database/Phishing.Database/master/phishing-domains-ACTIVE.txt
- Project: https://github.com/Phishing-Database/Phishing.Database
- Licence: MIT (https://github.com/Phishing-Database/Phishing.Database/blob/master/LICENSE)
- Feeds ruleset: `phishing`
- Last fetched: 2026-11-30T22:28:32.799Z
- SHA-256: 70c6c2e24e6b3484e7ace27b079723e55937bc1f4cbd98bea38a472ec8e37326

MIT licence. Copyright (c) 2018-2025 Mitchell Krog and Nissar Chababy (Phishing.Database). Copyright 2021 Adguard Software Ltd (cname-trackers).

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions: The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## cname_trackers

- Source: https://raw.githubusercontent.com/AdguardTeam/cname-trackers/master/data/combined_disguised_trackers.txt
- Project: https://github.com/AdguardTeam/cname-trackers
- Licence: MIT (https://github.com/AdguardTeam/cname-trackers/blob/master/LICENSE)
- Feeds ruleset: `cname`
- Last fetched: 2026-11-30T22:28:34.998Z
- SHA-256: 0f5291602359eaacd1ad49c929a70df256535ff5a29c4934089b6d23123658e9

## cname_ads

- Source: https://raw.githubusercontent.com/AdguardTeam/cname-trackers/master/data/combined_disguised_ads.txt
- Project: https://github.com/AdguardTeam/cname-trackers
- Licence: MIT (https://github.com/AdguardTeam/cname-trackers/blob/master/LICENSE)
- Feeds ruleset: `cname`
- Last fetched: 2026-11-30T22:28:35.136Z
- SHA-256: d8e01c079ee6f03a6a118e7ba8d3f3143ea414c0abf9c4054ed950bd1bb15456

## Attribution

- EasyList, EasyPrivacy and EasyList Cookie List: the EasyList authors, https://easylist.to/
- RU AdList (advblock, cntblock): the RU AdList maintainers, https://forums.lanik.us/viewforum.php?f=102
- uBlock Origin filters (GPL v3): Raymond Hill and contributors, https://github.com/uBlockOrigin/uAssets
- AdGuard Russian and mobile filters (GPL v3): AdGuard Software and contributors, https://github.com/AdguardTeam/AdguardFilters
- URLhaus (abuse.ch, CC0) through the malware-filter mirror: https://gitlab.com/malware-filter/urlhaus-filter
- AdGuard cname-trackers (MIT): AdGuard Software and contributors, https://github.com/AdguardTeam/cname-trackers
- Phishing.Database (MIT): Mitchell Krog and Nissar Chababy, https://github.com/Phishing-Database/Phishing.Database
