## Overview

* [List of implementations](https://github.com/ietf-wg-masque/draft-ietf-masque-connect-udp/wiki/Implementations)
* [Interop matrix](https://docs.google.com/spreadsheets/d/1vti74IIN25stdyv8cuW7zHUHl3J7_DkkSdj3ECT2kIM/edit#gid=607315625)

## Core Features Tested

|Feature | code | details  |
|--------------------|:---:|------------------------|
| QUIC datagram negotiation | D | Negotiates QUIC DATAGRAM support |
| H3 SETTINGS negotiation | S | Negotiates H3 datagrams in SETTINGS |
| Valid CONNECT-UDP request | C | Send and receive a CONNECT-UDP request (yielding 200 OK) |
| Datagram proxying | P | Proxies a datagram flow over datagram frames |
| Datagram before 200 OK | E | Handles early datagrams sent before a 200 OK response |
| Stream chunk proxying | SC | Proxies over stream chunks |
