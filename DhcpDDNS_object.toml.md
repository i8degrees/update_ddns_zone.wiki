---
---

# DhcpDDNS_object.toml

```shell
comment = "DhcpDDNS"
source_page = "https://kea.readthedocs.io/en/latest/arm/ddns.html"
dns-server-timeout = 1000

[[forward-ddns.ddns-domains]]
comment = "cat ex.json | jq '.[\"forward-ddns\"][\"ddns-domains\"][0][\"dns-servers\"][1][\"ip-address\"]'"
name = "ha.home.arpa"
key-name = "sw2-axfr"

[[forward-ddns.ddns-domains.dns-servers]]
ip-address = "192.168.12.15"
port = 5300

[[forward-ddns.ddns-domains.dns-servers]]
ip-address = "192.168.12.16"
port = 5300

[[forward-ddns.ddns-domains]]
name = "home.arpa"
key-name = "sw2-axfr"

[[forward-ddns.ddns-domains.dns-servers]]
ip-address = "192.168.12.15"
port = 5300

[[forward-ddns.ddns-domains.dns-servers]]
ip-address = "192.168.12.16"
port = 5300

[forward-ddns.ddns-domains.user-context]
backup = false

[[reverse-ddns.ddns-domains]]
comment = "cat ex.json | jq '.[\"reverse-ddns\"][\"ddns-domains\"][0][\"dns-servers\"][1][\"key-name\"]'"
name = "14.168.192.in-addr.arpa"

[[reverse-ddns.ddns-domains.dns-servers]]
ip-address = "192.168.12.15"
port = 5300
key-name = "sw2-axfr"

[[reverse-ddns.ddns-domains.dns-servers]]
ip-address = "192.168.12.16"
port = 5300
key-name = "sw2-axfr"

[[reverse-ddns.ddns-domains]]
comment = "cat ex.json | jq '.[\"reverse-ddns\"][\"ddns-domains\"][0][\"dns-servers\"][1][\"key-name\"]'"
name = "12.168.192.in-addr.arpa"

[[reverse-ddns.ddns-domains.dns-servers]]
ip-address = "192.168.12.15"
port = 5300
key-name = "sw2-axfr"

[[reverse-ddns.ddns-domains.dns-servers]]
ip-address = "192.168.12.16"
port = 5300
key-name = "sw2-axfr"

[[tsig-keys]]
name = "sw2-axfr"
algorithm = "HMAC-SHA256"
secret = "xxx"
comment = "cat ex.json | jq '.[\"tsig-keys\"][0].name'"
```