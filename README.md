# Awesome Cordn

## About Cordn

Cordn is a protocol for private group messaging. Groups are end-to-end encrypted with MLS (RFC 9420), identity is a Nostr key pair rather than an account, and a coordinator orders each group's messages over Nostr relays without being able to read them.

- [Cordn, the protocol](https://github.com/Cordn-msg/cordn)
- [its specification](https://github.com/Cordn-msg/cordn/tree/master/spec)
- [cordn-web, a web client](https://github.com/Cordn-msg/cordn-web)

## Contents

- [Web client](#web-client) (2)
- [Mobile Client](#mobile-client) (2)
- [Desktop Client](#desktop-client) (2)
- [Coordinators](#coordinators) (3)
- [Public Starter Rooms](#public-starter-rooms) (3)
- [Tech &amp; Development](#tech--development) (2)
- [Learning &amp; Science](#learning--science) (1)
- [Social &amp; Chat](#social--chat) (4)

<!-- manual:start -->

## Web client

- **cordn.net**: The official Cordn web client — private group messaging with MLS end-to-end encryption and Nostr-based identity. Open source. [cordn.net](https://cordn.net)
- **Staircase**: Staircase's web app — a private messenger built on Cordn, with MLS-encrypted groups carried over Nostr relays. Installable as a PWA. [staircase.chat](https://staircase.chat)

## Mobile Client

- **Cordn for Android**: The official Cordn Android app — MLS end-to-end encrypted group messaging with Nostr identity. On Zapstore and Obtainium. [Cordn for Android](https://zapstore.dev/apps/org.cordn.app)
- **Staircase for Android**: Staircase's Android app — MLS-encrypted groups over Nostr relays, with your choice of coordinators. On Zapstore. [Staircase for Android](https://zapstore.dev/apps/tools.relay.staircase)

## Desktop Client

- **Hushroom by HiveTalk**: A native GPUI desktop client for Cordn — MLS group messaging with E2EE voice, video and screen-share calls. macOS, Linux and Windows. [Hushroom](https://github.com/HiveTalk/hushroom)
- **Staircase for desktop**: Staircase's Linux desktop app — deb, rpm and Arch packages (macOS planned). [Staircase releases](https://code.relay.tools/opensauce/staircase/-/releases)

## Coordinators

- **cordn-rs**: The Cordn coordinator server in Rust — orders and stores ciphertext it cannot read, reached over Nostr relays. [cordn-rs](https://github.com/Cordn-msg/cordn-rs)
- **cordn-go**: A native Go port of the Cordn MLS delivery coordinator. [cordn-go](https://github.com/bitkarrot/cordn-go)
- **newlay**: A self-hosted Nostr relay for Android and Linux with a built-in Cordn coordinator — run your own coordinator at home. [newlay](https://code.relay.tools/opensauce/newlay)

<!-- manual:end -->

## Public Starter Rooms

Rooms on [Cordn](https://github.com/Cordn-msg/cordn) that want to be found, sorted by topic.

To add, change or remove a room, ask Scout in [Room of Rooms](https://cordn.net/chat/cordn1qgwhwumn8ghj7cm0wfjxutnhd9ex2tngd9mx2arpd34jummjvuqjqnksxlc6lcxalact8vlc64hh9x3gsd0p6kqn36f2yg984acj0l4sqqjxzvryxsmk2wps95mrwct9956r2vf3943rsvrz956xxepjxqcnyce5xqmrjlvknag). Its admins check each entry before it appears here, or [make a PR here](https://github.com/hivestr/awesome-cordn) editing `rooms.json` on GitHub.

**How joining works:** a link below only asks to join. One of the room's own admins has to let you in. Rooms are listed as the people who added them describe them; nobody here vouches for them.

- **Cordn**: The public room for the Cordn protocol\: questions, help and talk about Cordn apps, clients and coordinators. [Join Cordn](https://cordn.net/chat/cordn1qgvhwumn8ghj7un9d3shjtnrdah8getcw3mx6tn0wfnsy9nhwden5te0wfjkccte9ec8y6tdv9kzumn9wspp6amnwvaz7tmrdaexgm3wvejk2ern9eex2mrp0yh8gmm0d3eszgyjw57tuclfg0gvfgxxr469gduf9tmwnrchnnsy575x82k5uq9355qzgdpcv4snqvehxuknscf3xqkngvecxvknjvfj8ykkzwfj8p3k2ct9xqerxvshng3mp)
- **Room of Rooms**: Scout's home room on Cordn\: ask to join to find rooms in the public directory or request a listing. [Join Room of Rooms](https://cordn.net/chat/cordn1qgwhwumn8ghj7cm0wfjxutnhd9ex2tngd9mx2arpd34jummjvuqjqnksxlc6lcxalact8vlc64hh9x3gsd0p6kqn36f2yg984acj0l4sqqjxzvryxsmk2wps95mrwct9956r2vf3943rsvrz956xxepjxqcnyce5xqmrjlvknag)
- **The Hushroom**: The community room for Hushroom by HiveTalk, the native Cordn desktop client — talk about the app, Cordn, and related projects. [Join The Hushroom](https://cordn.net/chat/cordn1qgwhwumn8ghj7cm0wfjxutnhd9ex2tngd9mx2arpd34jummjvuqjqnksxlc6lcxalact8vlc64hh9x3gsd0p6kqn36f2yg984acj0l4sqqjxyve5v3jrsd3594jnxdp4956rvcec943rwvm994jngve5v5enwdp4xqmxgtqxcsp)

## Tech &amp; Development

- **Bookshelf**: A chat about the Bookshelf app, bug reports and feature requests. [Join Bookshelf](https://cordn.net/chat/cordn1qgvhwumn8ghj7un9d3shjtnrdah8getcw3mx6tn0wfnsyxnhwden5te0wfjkcctexghxxmmww3jhsarkd5hx7un8qgt8wumn8ghj7un9d3shjtnswf5k6ctv9ehx2aqzr4mhxue69uhkxmmjv3hzuen9v4j8xtnjv4kxz7fww3hk7mrnqysfyafuhe37js7scjsvv8t52smcj2hkax83088qffagvw4dfcqtrfgqysmrwwtpxf3rqvpdxsmxzcedx3jkxwfdvfjrvvfdxsekvdmz8yckxdp4xp3s6mydp3)
- **Ngit**: A room to discuss ngit \(gitworkshop.dev\) and Nostr git repository management/use/hosting. [Join Ngit](https://cordn.net/chat/cordn1qgv8wumn8ghj7mn9wakxz7fwwfjkccte9e6x7mmvwvqjqpunqu2rfdyfzrw08zl6ld6t5c8fej4lttkcrdzkw50uhf677cplqqjxydmzvfnrsdph943rsdp5956rqve594snjef395urwdpsxs6rsv3svs6rxn4x5xk)

## Learning &amp; Science

- **The Genesis Consilience**: A debate room for discussing all things educational and philosophical [Join The Genesis Consilience](https://cordn.net/chat/cordn1qgwhwumn8ghj7cm0wfjxutnxv4jkguewwfjkccte9e6x7mmvwvqjqs8q8exe2f7vx7yu36czgajdktxveysseldw3xqhx4tp7y7wk9hpqqjx2v35ve3nqwpe95ek2c3c956xxe3c943rycmy94snwc3cxg6x2vfs8y6nzy5d5kw)

## Social &amp; Chat

- **Deep Talks**: Long-winded conversations about philosophy, culture and more [Join Deep Talks](https://cordn.net/chat/cordn1qgvhwumn8ghj7un9d3shjtnrdah8getcw3mx6tn0wfnsyxnhwden5te0wfjkcctexghxxmmww3jhsarkd5hx7un8qgt8wumn8ghj7un9d3shjtnswf5k6ctv9ehx2aqzr4mhxue69uhkxmmjv3hzuen9v4j8xtnjv4kxz7fww3hk7mrnqysfyafuhe37js7scjsvv8t52smcj2hkax83088qffagvw4dfcqtrfgqysexgcf4x4nrzvedvgmn2dpdxsenzepd8qursv3d8qexgdp38pjkzvnpx5uqer3gcz)
- **LittleBit's General**: LittleBit's main community on Cordn. Games, tech, banter. [Join LittleBit's General](https://cordn.net/chat/cordn1qgvhwumn8ghj7un9d3shjtnrdah8getcw3mx6tn0wfnsyxnhwden5te0wfjkcctexghxxmmww3jhsarkd5hx7un8qgt8wumn8ghj7un9d3shjtnswf5k6ctv9ehx2aqpyzf82097v05585xy5rrp6az5x7yj4ahf3uteecz202rr4t2wqzc62qpyx3nrzdmrxejxxtfhxsmkztf5xycn2tfcx9jrqtfhx3skvefjxuukyefs8qyw8pfy)
- **The Grumpy Cat Club**: Just a place for grumpy cats to hang out in [Join The Grumpy Cat Club](https://cordn.net/chat/cordn1qgwhwumn8ghj7cm0wfjxutnxv4jkguewwfjkccte9e6x7mmvwvqjqs8q8exe2f7vx7yu36czgajdktxveysseldw3xqhx4tp7y7wk9hpqqjxyv34xqekvwp5956kzvrr956rzvpe943xxcfs956k2wr9vdjnzepjvservjllnme)
- **The Meme Room**: Meme stream media for your entertainment. [Join The Meme Room](https://cordn.net/chat/cordn1qgv8wumn8ghj7mn9wakxz7fwwfjkccte9e6x7mmvwvqjqpunqu2rfdyfzrw08zl6ld6t5c8fej4lttkcrdzkw50uhf677cplqqjxxvf5venrwdt9943nwwrp956rzvf394skgdnx95ex2ep3x5unqvp3xyurg270x3c)

---

Written by a program from [rooms.json](rooms.json), last changed 2027-01-02. Sections between the manual markers are kept as edited on GitHub; everything else is regenerated.
