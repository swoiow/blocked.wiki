## Collect Rules

* https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/reject-list.txt
* https://raw.githubusercontent.com/privacy-protection-tools/anti-AD/master/anti-ad-domains.txt
* https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/win-spy.txt
* https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/win-extra.txt
* https://github.com/StevenBlack/hosts
  > covert hosts file to domains only
  > `sed 's/^0\.0\.0\.0 //g' StevenBlack.hosts > domains.txt`


> List from [ads](https://github.com/c-mueller/ads/blob/master/docs/lists.md)
* https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
* https://mirror1.malwaredomains.com/files/justdomains
* ~http://sysctl.org/cameleon/hosts~
* https://zeustracker.abuse.ch/blocklist.php?download=domainblocklist
* https://s3.amazonaws.com/lists.disconnect.me/simple_tracking.txt
* https://s3.amazonaws.com/lists.disconnect.me/simple_ad.txt


***

## Stats Rules

```
2021/09/27 14:16:43 [INFO] bloom filter m:5065050 k:12
2021/09/27 14:16:43 [INFO] plugin/adblock: Loaded rules:54914 from `adblock/gen/rules/anti-ad-domains.txt`.
2021/09/27 14:16:43 [INFO] plugin/adblock: Loaded rules:89357 from `adblock/gen/rules/domains.txt`.
2021/09/27 14:16:43 [INFO] plugin/adblock: Loaded rules:10815 from `adblock/gen/rules/reject-list.txt`.
2021/09/27 14:16:43 [INFO] plugin/adblock: Loaded rules:573 from `adblock/gen/rules/simple_ad.txt`.
2021/09/27 14:16:43 [INFO] plugin/adblock: Loaded rules:8 from `adblock/gen/rules/simple_tracking.txt`.
2021/09/27 14:16:43 [INFO] plugin/adblock: Loaded rules:275 from `adblock/gen/rules/win-extra.txt`.
2021/09/27 14:16:43 [INFO] plugin/adblock: Loaded rules:8 from `adblock/gen/rules/win-spy.txt`.
```