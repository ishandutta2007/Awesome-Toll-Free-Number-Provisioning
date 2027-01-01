# Awesome-Toll-Free-Number-Provisioning

# Top Toll-Free Number Provisioning Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Instant Toll-Free DID Search & Allocation, RespOrg Management, SIP Trunking Routing, Number Porting & Telecom Inventory*  
**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Toll-Free Number Provisioning**. These tools enable businesses, CPaaS builders, and telecom operators to search, reserve, provision, port, and route toll-free numbers (800, 888, 877, 866, 855, 844, 833, and international freephone DIDs)—handling SMS/MMS enablement, RespOrg management, CNAM/Caller ID configuration, and programmable SIP trunking.

**Examples** include Twilio Toll-Free Numbers, Bandwidth, Telnyx, Vonage, Sinch, Plivo, RingCentral, Grasshopper, OpenPhone, and 8x8 (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted CPaaS platforms, DID inventory & routing databases, multi-tenant PBX/SBC systems, and E.164 numbering utilities — ideal for telecom engineers, VoIP architects, and developers building programmable telephony infrastructure.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Twilio Toll-Free Numbers](https://twilio.com)**  
  Programmable voice and messaging platform offering instant REST API search, purchase, and configuration of domestic and international toll-free numbers with high-throughput SMS verification.

- **[Bandwidth](https://bandwidth.com)**  
  Tier-1 cloud communications carrier and RespOrg providing direct-to-carrier toll-free number ordering, dynamic routing, SMS/MMS enablement, and automated number porting APIs.

- **[Telnyx](https://telnyx.com)**  
  Global real-time communications platform offering instant toll-free DID provisioning via API/portal, elastic SIP trunking, Bring Your Own Carrier (BYOC), and toll-free SMS verification.

- **[Vonage](https://vonage.com)**  
  Enterprise CPaaS and cloud communications provider supporting global toll-free number inventory search, programmable webhook assignment, and unified voice/SMS routing.

- **[Sinch](https://sinch.com)**  
  Global cloud communications leader delivering programmatic toll-free and local DID provisioning, carrier-grade voice trunking, and omnichannel messaging compliance.

- **[Plivo](https://plivo.com)**  
  Cloud communications platform featuring REST APIs to search, rent, and manage toll-free numbers across 60+ countries with built-in SIP trunking and SMS/voice routing.

- **[RingCentral](https://ringcentral.com)**  
  Enterprise UCaaS and contact center suite providing instant toll-free and vanity number acquisition, automated IVR assignment, and global number porting.

- **[Grasshopper](https://grasshopper.com)**  
  Virtual phone system tailored for small businesses and entrepreneurs offering quick 800/833/844/855/866/877/888 vanity toll-free number selection, extensions, and call forwarding.

- **[OpenPhone (Quo)](https://openphone.com)**  
  Collaborative business phone platform enabling teams to provision North American toll-free numbers in seconds with shared inboxes, auto-attendants, and CRM integrations.

- **[8x8](https://8x8.com)**  
  Cloud UCaaS and CCaaS provider supporting global toll-free and ITFS (International Toll-Free Service) number provisioning with centralized enterprise routing.

- **[Somos (RouteLink & TFNRegistry)](https://somos.com)**  
  Official North American Toll-Free Number Administrator providing RespOrgs and enterprises with direct API access for toll-free number reservation, routing, and management.

- **[SignalWire](https://signalwire.com/)**  
  Developer-first programmable unified communications platform offering REST APIs for instant toll-free number provisioning, AI voice agents, and low-latency SIP routing.

## Open-Source GitHub Projects

- **[Fonoster](https://github.com/fonoster/fonoster)**  
  Open-source programmable telecommunications platform (Twilio alternative) featuring REST APIs and SDKs for managing numbers, SIP trunks, domains, and programmable voice applications.

- **[Jambonz](https://github.com)**  
  Open-source CPaaS voice gateway built for telecom carriers and enterprises to assign DIDs/toll-free numbers, configure SIP trunks, and route calls via WebSockets or webhooks.

- **[Kamailio](https://github.com)**  
  Carrier-grade open-source SIP server with `dispatcher`, `carrierroute`, `drouting`, and `alias_db` modules for high-volume toll-free DID routing and least-cost routing (LCR).

- **[OpenSIPS](https://github.com/OpenSIPS/opensips)**  
  Enterprise open-source SIP proxy and Session Border Controller featuring dynamic routing (`drouting`), dialplan translation, and multi-carrier toll-free trunk orchestration.

- **[FreeSWITCH](https://github.com/signalwire/freeswitch)**  
  Software-defined open-source telecom stack supporting high-density toll-free inbound DID routing, XML/JSON dialplans, multi-tenancy, and WebRTC/SIP bridging.

- **[Asterisk](https://github.com)**  
  Foundational open-source PBX and telephony toolkit enabling customizable toll-free DID inbound routing, IVR auto-attendants, queues, and PJSIP trunking.

- **[FusionPBX](https://github.com)**  
  Multi-tenant open-source web management platform for FreeSWITCH featuring visual DID/toll-free number inventory management, inbound destination routing, and ring groups.

- **[FreePBX](https://github.com)**  
  Widely deployed open-source GUI for Asterisk offering structured Inbound Routes for toll-free DIDs, time-based routing, IVRs, and trunk failover.

- **[Wazo Platform](https://github.com)**  
  Open-source, API-first programmable telecom engine built atop Asterisk and Kamailio providing multi-tenant DID/number provisioning APIs and UCaaS/CPaaS workflows.

- **[Kazoo (2600Hz)](https://github.com)**  
  Distributed, multi-tenant open-source cloud telecom platform featuring granular number lifecycle states (`available`, `reserved`, `in_service`, `port_in`), carrier modules, and REST APIs.

- **[ASTPP](https://github.com)**  
  Open-source VoIP billing, DID inventory management, and switching solution built on FreeSWITCH for provisioning toll-free numbers, rating calls, and managing resellers.

- **[MagnusBilling](https://github.com)**  
  Open-source telecom billing and DID provisioning platform combining Asterisk and PHP/ExtJS to assign toll-free numbers, manage SIP trunks, and automate recurring DID billing.

- **[dSIPRouter](https://github.com)**  
  Open-source web GUI and API wrapper for Kamailio and RTPEngine simplifying SIP trunking, carrier DID mapping, and Microsoft Teams/PBX routing.

- **[Routr](https://github.com)**  
  Lightweight, cloud-native open-source SIP proxy, registrar, and location server engineered for routing DIDs and numbers across multi-tenant VoIP networks.

- **[Drachtio](https://github.com)**  
  High-performance Node.js-controlled SIP server framework allowing developers to build custom programmatic toll-free call routing and carrier gateway logic.

- **[Siremis](https://github.com/asipto/siremis)**  
  Open-source web management interface for Kamailio enabling administrators to manage DID aliases, routing tables, ACLs, and accounting records.

- **[MikoPBX](https://github.com)**  
  Modern, Docker-ready open-source IP PBX built on Asterisk 22 with a clean REST API and web UI for configuring SIP trunks and inbound toll-free routing.

- **[CGRateS](https://github.com)**  
  Real-time enterprise telecom rating and charging engine supporting toll-free reverse-charge billing, per-second/per-minute CDR rating, and carrier cost optimization.

- **[libphonenumber (Google)](https://github.com)**  
  Industry-standard open-source library for parsing, formatting, and validating international and toll-free (`TOLL_FREE` number type) phone numbers across every country.

### Additional Strong Open-Source Options

- **[RTPEngine](https://github.com)** for kernel-space RTP media proxying, transcoding, and SRTP bridging behind SIP toll-free gateways.
- **[HOMER (SIPCAPTURE)](https://github.com)** for troubleshooting inbound toll-free SIP `INVITE` signaling, carrier 4xx/5xx failures, and post-dial delay.
- **[FreeRADIUS](https://github.com)** for AAA (Authentication, Authorization, and Accounting) integration with SIP proxies during toll-free call origination.
- **[NetBox](https://github.com)** (with telecom/circuit plugins) for tracking carrier trunks, RespOrg allocations, and enterprise DID number blocks as infrastructure-as-code.
- **[SIPp](https://github.com)** for load-testing toll-free inbound call routing, IVR concurrency, and carrier failover scenarios.

**Frameworks for building custom systems**: Combine **Fonoster** or **Jambonz** with **Kamailio / OpenSIPS**, **FreeSWITCH**, and **libphonenumber** to build a self-hosted, multi-tenant toll-free number provisioning and programmable routing platform.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.
