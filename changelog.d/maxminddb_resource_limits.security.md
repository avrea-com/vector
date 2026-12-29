The `geoip` and `mmdb` enrichment tables no longer hang or exhaust memory on a
crafted MaxMind database (RUSTSEC-2026-0712). A lookup that exceeds the
decoder's limits returns no result, and a database with an unsupported major
format or IP version, an empty search tree or a build time that cannot be
represented is refused when the table loads.

authors: jtiensuu-avrea
