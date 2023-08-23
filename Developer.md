# Building from source
Generally all platforms and arches supported by rust but _properly configured_.

Note:
- windows aarch64 won't build with ring

## Dependencies
`openssl` - in the case you build with those options **(default)**
```toml
minreq = { version="*", features = ["https-native"] }
trust-dns-resolver = {version = "*", features = ["dns-over-native-tls", "dnssec-openssl"]}
```

Although there may be few config options you would like to change:

1. You may get rid of openssl dependency by just changing `dnssec-openssl` to `dnssec-ring`. Eventually by removing that feature, but there won't be dnssec.
2. `*-native` is wrapper of system library. But you may want to explicitly mark openssl
3. If you need to fetch non-ascii domains, you should add `punycode` feature


See [minireq docs](https://docs.rs/minreq/latest/minreq/#additional-features)
See [trust-dns docs](https://docs.rs/trust-dns-resolver/latest/trust_dns_resolver/#dns-over-tls-and-dns-over-https)