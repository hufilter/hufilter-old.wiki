## Milyen hufilter változatok vannak?

A hufilter által biztosított szűrőlisták / Filter lists provided by hufilter:

| Szempont | [hufilter.txt](https://raw.githubusercontent.com/hufilter/hufilter/master/hufilter.txt) | [hufilter-abp.txt](https://raw.githubusercontent.com/hufilter/hufilter/master/hufilter-abp.txt) | [hufilter-ublock.txt](https://raw.githubusercontent.com/hufilter/hufilter/master/hufilter-ublock.txt) | [hufilter-adguard.txt](https://raw.githubusercontent.com/hufilter/hufilter/master/hufilter-adguard.txt) | [hufilter-selfpromo.txt](https://raw.githubusercontent.com/hufilter/hufilter/master/hufilter-selfpromo.txt) | [hufilter-dns.txt](https://raw.githubusercontent.com/hufilter/hufilter/master/hufilter-dns.txt) |
|--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Hirdetések blokkolása / Block ads | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :white_circle: | :yellow_circle: |
| Nyomkövetők blokkolása / Block trackers | :white_circle: | :green_circle: | :green_circle: | :green_circle: | :white_circle: | :yellow_circle: |
| Zavaró elemek blokkolása / Block annoyances | :white_circle: | :green_circle: | :green_circle: | :green_circle: | :white_circle: | :white_circle: |
| Adblock detekció blokkolása / Block adblock detectors | :white_circle: | :yellow_circle: | :green_circle: | :green_circle: | :white_circle: | :white_circle: |
| Fejlett szabályok / Advanced rules | :white_circle: | :white_circle: | :green_circle: | :green_circle: | :white_circle: | :white_circle: |
| Önpromóció blokkolása / Block self-promotion | :white_circle: | :white_circle: | :white_circle: | :white_circle: | :green_circle: | :white_circle: |
| DNS szűrés / DNS filtering | :white_circle: | :white_circle: | :white_circle: | :white_circle: | :white_circle: | :green_circle: |
| Ajánlott szűrő / Recommended filter | | | :star: | :star: | :star: | :star: |
| Ajánlott reklámblokkoló / Recommended adblocker | ![](https://i.ibb.co/wy0Xqjm/ab.png) [AdBlock](https://getadblock.com/)<br> ![](https://i.ibb.co/VWkXHfW/abp.png) [Adblock Plus](https://adblockplus.org) | ![](https://i.ibb.co/wy0Xqjm/ab.png) [AdBlock](https://getadblock.com/)<br> ![](https://i.ibb.co/VWkXHfW/abp.png) [Adblock Plus](https://adblockplus.org) | ![](https://i.ibb.co/MskKKGZ/ublock.png) [uBlock Origin](https://github.com/gorhill/uBlock) | ![](https://i.ibb.co/rch274D/adguard.png) [AdGuard](https://adguard.com)<br> ![](https://i.ibb.co/P57DX8R/ad-ultimate.png) [AdBlocker Ultimate](https://adblockultimate.net/) | ![](https://i.ibb.co/wy0Xqjm/ab.png) [AdBlock](https://getadblock.com/)<br> ![](https://i.ibb.co/VWkXHfW/abp.png) [Adblock Plus](https://adblockplus.org)<br>![](https://i.ibb.co/MskKKGZ/ublock.png) [uBlock Origin](https://github.com/gorhill/uBlock)<br>![](https://i.ibb.co/rch274D/adguard.png) [AdGuard](https://adguard.com)<br> ![](https://i.ibb.co/P57DX8R/ad-ultimate.png) [AdBlocker Ultimate](https://adblockultimate.net/) | ![](https://i.ibb.co/rch274D/adguard.png) [AdGuard Home](https://adguard.com/en/adguard-home/overview.html)<br> ![](https://i.ibb.co/qmmnw2Q/pihole.png) [Pi-hole](https://pi-hole.net/)<br> ![](https://i.ibb.co/9YZqry9/rethinkdns.png) [Rethink DNS](https://github.com/celzero/rethink-app) |

- **Ajánlott konfiguráció:** DNS szűrés + uBlock/AdGuard szűrő + Self-promotion szűrő
- **Recommended configuration:** DNS filtering + uBlock/AdGuard filter + Self-promotion filter

Általánosságban elmondható, hogy a legtöbb hirdetésblokkolóval működik az [Adblock Plus listánk](https://raw.githubusercontent.com/hufilter/hufilter/master/hufilter-abp.txt) / In general, [our Adblock Plus list](https://raw.githubusercontent.com/hufilter/hufilter/master/hufilter-abp.txt) works with most ad blockers.