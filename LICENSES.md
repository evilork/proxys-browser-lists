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
- Last fetched: 2026-11-30T21:19:21.922Z, list version 202611302111
- SHA-256: 3d4f76f1fb5242c3cdb5b4391af68966bb012752a2ac66e4d02c9b6d7477d459

EasyList and EasyPrivacy are dual-licensed under the GNU GPL v3 or later and CC BY-SA 3.0 (the Creative Commons Attribution-ShareAlike licence). We use them under CC BY-SA 3.0: the derived DNR rulesets and cosmetic data keep the same ShareAlike terms and must carry this attribution.

## easyprivacy

- Source: https://easylist.to/easylist/easyprivacy.txt
- Project: https://easylist.to/
- Licence: GPL-3.0-or-later OR CC-BY-SA-3.0 (https://easylist.to/pages/licence.html)
- Feeds ruleset: `easyprivacy`
- Last fetched: 2026-11-30T21:19:22.157Z, list version 202611302115
- SHA-256: fdf9a63d580234a96686fb3fea9f8e9301a0d702de34ad28d5f055c1b323d22e

## ru_adlist

- Source: https://easylist-downloads.adblockplus.org/advblock.txt
- Project: https://forums.lanik.us/viewforum.php?f=102
- Licence: CC-BY-3.0 (https://creativecommons.org/licenses/by/3.0/)
- Feeds ruleset: `ru_adlist`
- Last fetched: 2026-11-30T21:19:23.608Z, list version 202611302113
- SHA-256: 8d2be223dd1b6b2c923e3e1c15b2bc7c0ae61655dc3d1f7e7846d823d622d42f

Licensed under CC BY 3.0 (Creative Commons Attribution). The derived rulesets and cosmetic data must carry this attribution.

## ru_adlist_counters

- Source: https://easylist-downloads.adblockplus.org/cntblock.txt
- Project: https://forums.lanik.us/viewforum.php?f=102
- Licence: CC-BY-3.0 (https://creativecommons.org/licenses/by/3.0/)
- Feeds ruleset: `ru_adlist`
- Last fetched: 2026-11-30T21:19:24.535Z, list version 202611302113
- SHA-256: 1769956dedd2fefa32c72c560ff6cc30a572bcc5308af4e82f51943a9d7301ae

## easylist_cookie

- Source: https://secure.fanboy.co.nz/easylist-cookie.txt
- Project: https://easylist.to/
- Licence: CC-BY-3.0 (https://creativecommons.org/licenses/by/3.0/)
- Feeds ruleset: `cookies`
- Last fetched: 2026-11-30T21:19:24.987Z
- SHA-256: 32acb534a9e6e783e5310aa46cbfc14a6c5f3d711fb35e92aab8e9a90fb715c7

## ubo_filters

- Source: https://ublockorigin.github.io/uAssets/filters/filters.min.txt
- Project: https://github.com/uBlockOrigin/uAssets
- Licence: GPL-3.0 (https://github.com/uBlockOrigin/uAssets/blob/master/LICENSE)
- Feeds ruleset: `ubo`
- Last fetched: 2026-11-30T21:19:25.345Z
- SHA-256: d9f2c5ac30888e5d46a2c50ac4f4f79b9a17e6bf3aeb54f1350eaf09fad9b036

GNU GPL v3. The filter data derived from these lists stays under the GPL v3; the source lists are public at the addresses above and the converter only changes their format. The browser's own code is not derived from them.

## ubo_unbreak

- Source: https://ublockorigin.github.io/uAssets/filters/unbreak.min.txt
- Project: https://github.com/uBlockOrigin/uAssets
- Licence: GPL-3.0 (https://github.com/uBlockOrigin/uAssets/blob/master/LICENSE)
- Feeds ruleset: `ubo`
- Last fetched: 2026-11-30T21:19:25.404Z
- SHA-256: 958ef8e4f4a2efed1cdfa9a4876b4137e2829488a29e1da3dbfa916c05b76599

## ubo_quick_fixes

- Source: https://ublockorigin.github.io/uAssets/filters/quick-fixes.min.txt
- Project: https://github.com/uBlockOrigin/uAssets
- Licence: GPL-3.0 (https://github.com/uBlockOrigin/uAssets/blob/master/LICENSE)
- Feeds ruleset: `ubo`
- Last fetched: 2026-11-30T21:19:25.525Z
- SHA-256: f41b382b3b1fb621f325cdee97d8102de734f63d2b10492a049aad741360a704

## adguard_ru

- Source: https://filters.adtidy.org/extension/ublock/filters/1.txt
- Project: https://github.com/AdguardTeam/AdguardFilters
- Licence: GPL-3.0 (https://github.com/AdguardTeam/AdguardFilters/blob/master/LICENSE)
- Feeds ruleset: `adguard`
- Last fetched: 2026-11-30T21:19:27.794Z, list version 2.1.9 build 90
- SHA-256: d51f460eea805a9857c833e35d6b97d09946859897e6f0825ddc142395af42fe

## adguard_base

- Source: https://filters.adtidy.org/extension/ublock/filters/2_without_easylist.txt
- Project: https://github.com/AdguardTeam/AdguardFilters
- Licence: GPL-3.0 (https://github.com/AdguardTeam/AdguardFilters/blob/master/LICENSE)
- Feeds ruleset: `adguard`
- Last fetched: 2026-11-30T21:19:29.594Z, list version 2.5.8 build 28
- SHA-256: 6d119e403fafc0c8a54a66218f9b7b73314bd859c312a67a3b77fe05fd461514

## adguard_mobile

- Source: https://filters.adtidy.org/extension/ublock/filters/11.txt
- Project: https://github.com/AdguardTeam/AdguardFilters
- Licence: GPL-3.0 (https://github.com/AdguardTeam/AdguardFilters/blob/master/LICENSE)
- Feeds ruleset: `adguard`
- Last fetched: 2026-11-30T21:19:30.805Z, list version 2.0.73 build 75
- SHA-256: 643d3429f2296ce1d893b4cf5ccbf43c31f4e494145f627cb674059cbf35eecd

## urlhaus_domains

- Source: https://malware-filter.gitlab.io/malware-filter/urlhaus-filter-domains-online.txt
- Project: https://gitlab.com/malware-filter/urlhaus-filter
- Licence: CC0-1.0 (https://creativecommons.org/publicdomain/zero/1.0/)
- Feeds ruleset: `phishing`
- Last fetched: 2026-11-30T21:19:31.602Z
- SHA-256: 3bc12d67fa657de2192a283322868d6afd9cfa8c58ba03f426285d8d6a6f85df

Public domain dedication (CC0 1.0): no conditions. Listed for provenance.

## phishing_database

- Source: https://raw.githubusercontent.com/Phishing-Database/Phishing.Database/master/phishing-domains-ACTIVE.txt
- Project: https://github.com/Phishing-Database/Phishing.Database
- Licence: MIT (https://github.com/Phishing-Database/Phishing.Database/blob/master/LICENSE)
- Feeds ruleset: `phishing`
- Last fetched: 2026-11-30T21:19:33.285Z
- SHA-256: 70c6c2e24e6b3484e7ace27b079723e55937bc1f4cbd98bea38a472ec8e37326

MIT licence. Copyright (c) 2018-2025 Mitchell Krog and Nissar Chababy (Phishing.Database). Copyright 2021 Adguard Software Ltd (cname-trackers).

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions: The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## cname_trackers

- Source: https://raw.githubusercontent.com/AdguardTeam/cname-trackers/master/data/combined_disguised_trackers.txt
- Project: https://github.com/AdguardTeam/cname-trackers
- Licence: MIT (https://github.com/AdguardTeam/cname-trackers/blob/master/LICENSE)
- Feeds ruleset: `cname`
- Last fetched: 2026-11-30T21:19:34.806Z
- SHA-256: 0f5291602359eaacd1ad49c929a70df256535ff5a29c4934089b6d23123658e9

## cname_ads

- Source: https://raw.githubusercontent.com/AdguardTeam/cname-trackers/master/data/combined_disguised_ads.txt
- Project: https://github.com/AdguardTeam/cname-trackers
- Licence: MIT (https://github.com/AdguardTeam/cname-trackers/blob/master/LICENSE)
- Feeds ruleset: `cname`
- Last fetched: 2026-11-30T21:19:35.156Z
- SHA-256: d8e01c079ee6f03a6a118e7ba8d3f3143ea414c0abf9c4054ed950bd1bb15456

## Attribution

- EasyList, EasyPrivacy and EasyList Cookie List: the EasyList authors, https://easylist.to/
- RU AdList (advblock, cntblock): the RU AdList maintainers, https://forums.lanik.us/viewforum.php?f=102
- uBlock Origin filters (GPL v3): Raymond Hill and contributors, https://github.com/uBlockOrigin/uAssets
- AdGuard Russian and mobile filters (GPL v3): AdGuard Software and contributors, https://github.com/AdguardTeam/AdguardFilters
- URLhaus (abuse.ch, CC0) through the malware-filter mirror: https://gitlab.com/malware-filter/urlhaus-filter
- AdGuard cname-trackers (MIT): AdGuard Software and contributors, https://github.com/AdguardTeam/cname-trackers
- Phishing.Database (MIT): Mitchell Krog and Nissar Chababy, https://github.com/Phishing-Database/Phishing.Database
