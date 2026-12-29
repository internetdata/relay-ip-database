# [<img src="https://s3.internetdata.io/internetdata-public/brand/mark.svg" alt="InternetData" height="28"/>](https://internetdata.io/?utm_source=github&utm_medium=referral&utm_campaign=relay-ip-database) Relay IP Database

The IP ranges of iCloud Private Relay, Cloudflare WARP, Zscaler and other privacy relays and company web gateways, updated daily. You can see which service each range belongs to, and download all of it here for free, with no account.

## Download

**Updated December 29, 2026**

| File | What's in it | Size |
| --- | --- | --- |
| [`relay-ipv4.txt`](https://github.com/internetdata/relay-ip-database/releases/latest/download/relay-ipv4.txt) | 130,268 IPv4 ranges, one CIDR per line | 2.16 MB |
| [`relay-ipv6.txt`](https://github.com/internetdata/relay-ip-database/releases/latest/download/relay-ipv6.txt) | 43,618 IPv6 ranges, one CIDR per line | 1.00 MB |
| [`relay_ip_v1.csv.gz`](https://github.com/internetdata/relay-ip-database/releases/latest/download/relay_ip_v1.csv.gz) | The full database as a gzipped CSV, 185,225 rows | 1.19 MB |
| [`relay_ip_v1.mmdb`](https://github.com/internetdata/relay-ip-database/releases/latest/download/relay_ip_v1.mmdb) | The same rows as an MMDB, to look up an IP address | 1.14 MB |
| [`relay_provider_v1.csv.gz`](https://github.com/internetdata/relay-ip-database/releases/latest/download/relay_provider_v1.csv.gz) | The name and website behind each provider ID | 1.54 KB |

These links always give you the latest files. The [releases page](https://github.com/internetdata/relay-ip-database/releases) keeps each day's, with their checksums.

## Tell relays apart from VPNs

The people behind a relay are mostly ordinary visitors, like someone using Safari with Private Relay on, or staff whose company sends their traffic through a web gateway. If you block or flag VPNs, check this list first and let them through.

To work with one service, filter the CSV by its ID. This prints Apple's ranges:

```bash
curl -fsSL -O https://github.com/internetdata/relay-ip-database/releases/latest/download/relay_ip_v1.csv.gz
gunzip -c relay_ip_v1.csv.gz | awk -F, '$3 == "apple_private_relay" { print $1 " - " $2 }'
```

`relay_provider_v1.csv.gz` has the name and website behind each ID.

## Look up an IP address

With the MMDB, your own code can check each visitor without calling an API. In Python:

```python
# pip install maxminddb
import maxminddb

with maxminddb.open_database("relay_ip_v1.mmdb") as db:
    print(db.get("104.28.28.0"))
```

This prints `{'confidence': 'high', 'last_seen': '2026-12-28', 'provider': 'apple_private_relay'}`. An IP address that isn't in the database gives `None`.

Any MaxMind DB reader can open the file through its generic lookup, and so can our free [`mmdb`](https://github.com/internetdata/mmdb) command line tool: `mmdb read 104.28.28.0 relay_ip_v1.mmdb`.

## What's in the database

| Column | What it says |
| --- | --- |
| `start_ip` | Start IP of the IP range. |
| `end_ip` | End IP of the IP range. |
| `provider` | Relay/proxy provider's unique ID. |
| `confidence` | Confidence of the correctness of this observation. |
| `last_seen` | Last time this observation was made. |

A range stays in the file for 90 days after we last saw it there, and `confidence` says how sure we are of each one.

The [docs](https://docs.internetdata.io/database/relay-ip/relay-ip?utm_source=github&utm_medium=referral&utm_campaign=relay-ip-database) have the full schema.

## More IP data

- [Tor IP](https://github.com/internetdata/tor-ip-database): every Tor exit node and relay, free here too
- [InternetData's API](https://docs.internetdata.io/?utm_source=github&utm_medium=referral&utm_campaign=relay-ip-database): look up any IP address without downloading a file
- [All our databases](https://internetdata.io/databases?utm_source=github&utm_medium=referral&utm_campaign=relay-ip-database): geolocation, ASNs, VPNs, companies and more

## License

[CC BY-SA 4.0](LICENSE). Use it for anything you like, commercial work included. Credit InternetData with a link to [internetdata.io](https://internetdata.io/?utm_source=github&utm_medium=referral&utm_campaign=relay-ip-database), and if you publish a changed copy of the data, keep it under the same license.

## About InternetData

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.internetdata.io/internetdata-public/brand/logo-dark.svg"><img src="https://s3.internetdata.io/internetdata-public/brand/logo.svg" alt="InternetData" height="40"/></picture>](https://internetdata.io/?utm_source=github&utm_medium=referral&utm_campaign=relay-ip-database)

Geolocation, anonymity, ownership, network, service and domain data for any IP address, AS or domain, by API or as databases you download.
