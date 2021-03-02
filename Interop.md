## Overview

* [List of implementations](https://github.com/ietf-wg-masque/draft-ietf-masque-connect-udp/wiki/Implementations)
* [Interop matrix](https://docs.google.com/spreadsheets/d/1vti74IIN25stdyv8cuW7zHUHl3J7_DkkSdj3ECT2kIM/edit#gid=607315625)

## Core Features Tested

|Feature | code | details  |
|--------------------|:---:|------------------------|
| QUIC datagram negotiation | D | Successfully negotiate use of the QUIC datagram |
| H3 SETTINGS negotiation | S | Successfully negotiate use of the H3 settings for H3 datagrams |
| Valid CONNECT-UDP request | C | Send and receive a CONNECT-UDP request (yielding 200 OK) |
| Datagram proxying | P | Successfully proxy datagrams over a stream |
| Datagram before 200 OK | E | Optimistically send datagrams before receiving CONNECT-UDP 200 OK |
| Stream chunk proxying | SC | Support proxying chunked streams |
