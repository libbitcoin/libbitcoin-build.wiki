| repo                  | branch purpose       | branch   | pkg-config | tag               | tag signed | tag notes                                                             |
|-----------------------|----------------------|----------|------------|-------------------|:----------:|-----------------------------------------------------------------------|
| libbitcoin            |                      |          |            |                   |            |                                                                       |
|                       |                      | master   | 2.8.0      |                   |            |                                                                       |
|                       | release: bx, server  | version2 | 2.8.0      | v2.8.0            |     no     | Required by blockchain v2.0.0 and client v2.1.0.                      |
|                       | release: bx          | version2 | 2.7.0      | v2.7.0            |     no     | Corresponds to bx v2.0.0 and client v2.0.0.                           |
|                       | release: obelisk, sx | version1 | 1.0.10     | v2.0.10           |     no     | Corresponds to 1.0.10 in source, on branch frozen for obelisk and sx. |
|                       |                      |          |            | v2.0              |     yes    | Re-signing v2.0 release with new PGP key…                             |
|                       |                      |          |            | v1.4              |     yes    | various fixes and improvements.                                       |
|                       |                      |          |            | v1.0.10           |     yes    | updated version.hpp                                                   |
|                       |                      |          |            | v1.0.9            |     yes    | various small fixes.                                                  |
|                       |                      |          |            | v1.0.2            |     yes    | small api changes.                                                    |
|                       |                      |          |            | v1.0              |     yes    | libbitcoin 1.0 release for Debian inclusion.                          |
| libbitcoin-blockchain |                      |          |            |                   |            |                                                                       |
|                       |                      | master   | 2.0.0      |                   |            |                                                                       |
|                       | release: server      | version2 | 2.0.0      | v2.0.0            |     no     | Required by node v2.0.0.                                              |
|                       |                      |          |            |                   |            |                                                                       |
| libbitcoin-build      |                      |          |            |                   |            |                                                                       |
|                       |                      | master   | n/a        | bc-v2.8.0         |     no     |                                                                       |
|                       |                      |          |            | client-v2.1.0     |     no     |                                                                       |
|                       |                      |          |            | bx-v2.1.0         |     no     |                                                                       |
|                       |                      |          |            | blockchain-v2.0.0 |     no     |                                                                       |
|                       |                      |          |            | node-v2.0.0       |     no     |                                                                       |
|                       |                      |          |            | server-v2.0.0     |     no     |                                                                       |
|                       |                      | master   | n/a        | bc-v2.7.0         |     no     |                                                                       |
|                       |                      |          |            | bx-v2.0.0         |     no     |                                                                       |
|                       |                      |          |            | client-v2.0.0     |     no     |                                                                       |
| libbitcoin-consensus  |                      |          |            |                   |            |                                                                       |
|                       |                      | master   | 1.0.0      |                   |            |                                                                       |
| libbitcoin-client     |                      |          |            |                   |            |                                                                       |
|                       |                      | master   | 2.1.0      |                   |            |                                                                       |
|                       | release: bx          | version2 | 2.1.0      | v2.1.0            |     no     | Corresponds to bx v2.1.0.                                             |
|                       | release: bx          | version2 | 2.0.0      | v2.0.0            |     no     | Corresponds to bx v2.0.0.                                             |
| libbitcoin-explorer   |                      |          |            |                   |            |                                                                       |
|                       |                      | master   | 2.1.0      |                   |            |                                                                       |
|                       |                      | version2 | 2.1.0      | v2.1.0            |     no     | Upgrade for server stealth features.                                  |
|                       |                      | version2 | 2.0.0      | v2.0.0            |     no     | Initial release of bx, successor to sx.                               |
|                       |                      |          | 0.1.0      | v1.0              |     yes    | first major release of sx                                             |
|                       |                      |          | 0.1.0      | v0.2              |     yes    | initial public release.                                               |
| libbitcoin-node       |                      |          |            |                   |            |                                                                       |
|                       |                      | master   | 2.0.0      |                   |            |                                                                       |
|                       | release: server      | version2 | 2.0.0      | v2.0.0            |     no     | Required by server v2.0.0.                                            |
| libbitcoin-protocol   |                      |          |            |                   |            |                                                                       |
|                       |                      | master   | 2.0.0      |                   |            |                                                                       |
| libbitcoin-server     |                      |          |            |                   |            |                                                                       |
|                       | feature: protocol    | protocol | 3.0.0      |                   |            |                                                                       |
|                       |                      | master   | 2.0.0      |                   |            |                                                                       |
|                       |                      | version2 | 2.0.0      | v2.0.0            |     no     | Initial release of server, successor to obelisk.                      |
|                       | (obelisk 2.0)        |          | 0.1.1      |                   |            |                                                                       |