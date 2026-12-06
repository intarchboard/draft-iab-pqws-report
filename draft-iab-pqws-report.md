---
title: "Report from the IAB Workshop on Accelerating the Deployment of Post-Quantum Authentication"
abbrev: "PQWS Report"
category: info

docname: draft-iab-pqws-report-latest
submissiontype: IAB
workgroup: Internet Architecture Board
number:
date:
consensus: true
v: 3
keyword:
  - IAB workshop
  - post-quantum cryptography
  - authentication

venue:
  github: "intarchboard/draft-iab-pqws-report"
  latest: "https://intarchboard.github.io/draft-iab-pqws-report/draft-iab-pqws-report.html"

author:
 -
    fullname: Nick Sullivan
    email: nicholas.sullivan@gmail.com
 -
    fullname: Yaroslav Rosomakho
    email: yaroslavros@gmail.com

normative:

informative:
  RFC8554:
  RFC8391:
  RFC8701:
  RFC8996:
  RFC9794:
  RFC8555:
  RFC7030:
  RFC8894:
  RFC9000:
  RFC9147:
  RFC9126:
  RFC9440:
  RFC9261:
  I-D.ietf-plants-merkle-tree-certs-07:
  FIPS204:
    title: "Module-Lattice-Based Digital Signature Standard"
    target: https://doi.org/10.6028/NIST.FIPS.204
    author:
    - org: National Institute of Standards and Technology
    date: 2024-08
    seriesinfo:
      FIPS: 204
  FIPS205:
    title: "Stateless Hash-Based Digital Signature Standard"
    target: https://doi.org/10.6028/NIST.FIPS.205
    author:
    - org: National Institute of Standards and Technology
    date: 2024-08
    seriesinfo:
      FIPS: 205
  SP800-208:
    title: "Recommendation for Stateful Hash-Based Signature Schemes"
    target: https://doi.org/10.6028/NIST.SP.800-208
    author:
    - org: National Institute of Standards and Technology
    date: 2020-10
    seriesinfo:
      NIST SP: 800-208
  FIPS140-3:
    title: "Security Requirements for Cryptographic Modules"
    target: https://doi.org/10.6028/NIST.FIPS.140-3
    author:
    - org: National Institute of Standards and Technology
    date: 2019-03
    seriesinfo:
      FIPS: 140-3
  RFC9881:
  RFC9909:
  RFC9810:
  CNSA-FAQ:
    title: "The Commercial National Security Algorithm Suite 2.0 and Quantum Computing FAQ"
    target: https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF
    author:
    - org: National Security Agency
    date: 2024-12
  I-D.celi-wiggers-tls-authkem:
  RFC6797:
  RFC6347:
  NIST-PQC-CFP:
    title: "Submission Requirements and Evaluation Criteria for the Post-Quantum Cryptography Standardization Process"
    target: https://csrc.nist.gov/CSRC/media/Projects/Post-Quantum-Cryptography/documents/call-for-proposals-final-dec-2016.pdf
    author:
    - org: National Institute of Standards and Technology
    date: 2016-12
  RFC8032:
  ZSCALER-SLIDES:
    title: "Beyond Algorithm Choice, lessons from preparing a large cloud proxy for PQ authentication"
    ann: Slides presented on 11 October 2026.
    target: https://datatracker.ietf.org/doc/slides-pqws-11-1130-zscaler/
    author:
    - surname: Singh
      org: Zscaler
    date: 2026-10-11
  CHROMIUM-SLIDES:
    title: "Post-Quantum Authentication for the Web"
    ann: Slides presented on 12 October 2026.
    target: https://datatracker.ietf.org/doc/slides-pqws-12-1340-chromium/
    author:
    - surname: Benjamin
      org: Google/Chrome
    date: 2026-10-12
  RFC5011:
  RFC4210:
  RFC10073:
  ANNOUNCE:
    title: "IAB Workshop on Accelerating the Deployment of Post-Quantum Authentication (pqws)"
    target: https://datatracker.ietf.org/group/pqws/about/
    author:
      org: Internet Architecture Board
    date: false
  MATERIALS:
    title: "IAB Workshop on Accelerating the Deployment of Post-Quantum Authentication: Materials"
    target: https://datatracker.ietf.org/group/pqws/materials/
    author:
      org: Internet Architecture Board
    date: 2026-10
  CHAIRS-POST:
    title: "Post-Quantum Authentication: Up Next"
    target: https://www.ietf.org/blog/iab-pq-workshop-cfp/
    author:
    - fullname: Nick Sullivan
    - fullname: Yaroslav Rosomakho
    date: 2026-08-27
  CHATHAM-HOUSE:
    title: Chatham House Rule
    target: https://www.chathamhouse.org/about-us/chatham-house-rule
    author:
    - org: Chatham House
    date: 2026-10
  PAPER-S47:
    title: "TLS Preflight: smaller, faster and more private handshakes"
    target: https://datatracker.ietf.org/doc/slides-pqws-s47/
    author:
    - surname: Jackson
      org: Mozilla
    date: 2026
  PAPER-S31:
    title: "Post-Quantum Login and Authentication Problems in SD-WAN"
    target: https://datatracker.ietf.org/doc/slides-pqws-s31/
    author:
    - surname: Mulla
      org: Cisco
    date: 2026
  CISCO-SDWAN-SLIDES:
    title: "Post-Quantum Login and Authentication Problems in SD-WAN"
    ann: Slides presented on 12 October 2026.
    target: https://datatracker.ietf.org/doc/slides-pqws-12-0910-cisco-sdwan/
    author:
    - surname: Mulla
      org: Cisco
    date: 2026-10-12
  PAPER-S29:
    title: "Post-Quantum Authentication for BGPsec/RPKI, SRv6, and Agentic AI NetOps in Carrier Networks"
    target: https://datatracker.ietf.org/doc/slides-pqws-s29/
    author:
    - surname: Baviskar
      org: Cisco
    date: 2026
  PAPER-S26:
    title: "From End-to-End Test Deployment to Ecosystem Coordination: Lessons from Deploying Merkle Tree Certificates"
    target: https://datatracker.ietf.org/doc/slides-pqws-s26/
    author:
    - org: TrustAsia
    date: 2026
  PAPER-S49:
    title: "ML-DSA Certificate issuance and the managed-cloud gap"
    target: https://datatracker.ietf.org/doc/slides-pqws-s49/
    author:
    - org: Chainguard
    date: 2026
  PAPER-S32:
    title: "Report on the Implementation and Deployment of Merkle Tree Certificates for Post-Quantum Authentication"
    target: https://datatracker.ietf.org/doc/slides-pqws-s32/
    author:
    - org: ISRG/Let's Encrypt
    date: 2026
  PAPER-S22:
    title: "Post-quantum authentication for digital identity services in the cloud"
    target: https://datatracker.ietf.org/doc/slides-pqws-s22/
    author:
    - org: UK GDS
    date: 2026
  PAPER-S18:
    title: "How Merkle Trees Can Help Address Post-Quantum DNSSEC (and Other) Challenges"
    target: https://datatracker.ietf.org/doc/slides-pqws-s18/
    author:
    - surname: Sheth
      org: Verisign
    date: 2026
  PAPER-S51:
    title: "Making Post-Quantum Authentication Fit in Embedded Stacks"
    target: https://datatracker.ietf.org/doc/slides-pqws-s51/
    author:
    - surname: Chan
      org: PQShield
    date: 2026
  PAPER-S46:
    title: "Post-Quantum Authentication for the Web"
    target: https://datatracker.ietf.org/doc/slides-pqws-s46/
    author:
    - surname: Benjamin
      org: Google/Chrome
    date: 2026
  PAPER-S45:
    title: "Lessons from a Decade of Post-Quantum Authentication"
    target: https://datatracker.ietf.org/doc/slides-pqws-s45/
    author:
    - surname: Mattsson
      org: Ericsson
    date: 2026
  PAPER-S44:
    title: "Post-Quantum Authentication in Enterprise and Mobile Networks"
    target: https://datatracker.ietf.org/doc/slides-pqws-s44/
    author:
    - surname: Reddy
      org: Nokia
    date: 2026
  PAPER-S38:
    title: "Per-record ML-DSA-65 in a synchronous write path"
    target: https://datatracker.ietf.org/doc/slides-pqws-s38/
    author:
    - surname: Interlante
      org: Aleutian AI
    date: 2026
  PAPER-S36:
    title: "Position Paper - Accelerating the Deployment of Post-Quantum Authentication"
    target: https://datatracker.ietf.org/doc/slides-pqws-s36/
    author:
    - surname: Klaussner
      org: D-Trust
    date: 2026
  PAPER-S27:
    title: "Post-Quantum Authentication: Preparing Digital Identity for the Quantum Era"
    target: https://datatracker.ietf.org/doc/slides-pqws-s27/
    author:
    - surname: Gray
      org: Entrust
    date: 2026
  PAPER-S25:
    title: "PQ Authentication in Optical Transport Networks: Deployment Experience and Open Questions"
    target: https://datatracker.ietf.org/doc/slides-pqws-s25/
    author:
    - surname: Mullan
      org: Adva
    date: 2026
  PAPER-S23:
    title: "Cross-signed Cert Transition Challenges"
    target: https://datatracker.ietf.org/doc/slides-pqws-s23/
    author:
    - surname: Kampanakis
      org: AWS
    date: 2026
  PAPER-S21:
    title: "Beyond Algorithm Choice: Initial Lessons from Preparing a Large Cloud Proxy Service for Post-Quantum Authentication"
    target: https://datatracker.ietf.org/doc/slides-pqws-s21/
    author:
    - surname: Singh
      org: Zscaler
    date: 2026
  PAPER-S17:
    title: "Post Quantum Authentication at Netflix"
    target: https://datatracker.ietf.org/doc/slides-pqws-s17/
    author:
    - surname: McDiarmid-Sterling
      org: Netflix
    date: 2026
  PAPER-S15:
    title: "Package Signing with Post-Quantum Cryptography"
    target: https://datatracker.ietf.org/doc/slides-pqws-s15/
    author:
    - surname: Steindler
      org: GitHub/npm
    date: 2026
  PAPER-S11:
    title: "PQWS Workshop Submission - Keys, Hardware, and Software/Firmware Signing"
    target: https://datatracker.ietf.org/doc/slides-pqws-s11/
    author:
    - org: Crypto4A
    date: 2026
  PAPER-S08:
    title: "From Signature Generation to Operational Verification: Deployment Lessons from Hybrid Post-Quantum Software Signing in CI/CD"
    target: https://datatracker.ietf.org/doc/slides-pqws-s08/
    author:
    - surname: Silva
      org: Facti
    date: 2026
  GDS-SLIDES:
    title: "Post-quantum authentication for GOV.UK One Login"
    target: https://datatracker.ietf.org/doc/slides-pqws-11-0930-gds/
    author:
    - org: UK GDS
    date: 2026-10-11
  DTRUST-SLIDES:
    title: "Accelerating the Deployment of Post-Quantum Authentication"
    target: https://datatracker.ietf.org/doc/slides-pqws-11-0940-dtrust/
    author:
    - surname: Klaussner
      org: D-Trust
    date: 2026-10-11
  PQSHIELD-SLIDES:
    title: "Making Post-Quantum Authentication Fit in Embedded Stacks"
    ann: Slides presented on 11 October 2026.
    target: https://datatracker.ietf.org/doc/slides-pqws-11-1120-pqshield/
    author:
    - surname: Chan
      org: PQShield
    date: 2026-10-11
  ALEUTIAN-SLIDES:
    title: "Per-record ML-DSA-65 in a synchronous write path"
    ann: Slides presented on 11 October 2026.
    target: https://datatracker.ietf.org/doc/slides-pqws-11-1140-aleutian/
    author:
    - surname: Interlante
      org: Aleutian AI
    date: 2026-10-11
  CARR-BUDGET:
    title: "Post-quantum certificate chain budget: per-site projection against the initial congestion window"
    target: https://doi.org/10.5281/zenodo.21846142
    author:
    - surname: Carr
      org: Carr Digital LLC
    date: 2026-08
    seriesinfo:
      DOI: 10.5281/zenodo.21846142
  CARR-MATRIX:
    title: "PQC certificate compatibility matrix"
    target: https://doi.org/10.5281/zenodo.21749600
    author:
    - surname: Carr
      org: Carr Digital LLC
    date: 2026-08
    seriesinfo:
      DOI: 10.5281/zenodo.21749600
  CARR-SELECTION:
    title: "TLS server certificate chain selection under dual-stack deployment"
    target: https://doi.org/10.5281/zenodo.21911032
    author:
    - surname: Carr
      org: Carr Digital LLC
    date: 2026-08
    seriesinfo:
      DOI: 10.5281/zenodo.21911032
  FACTI-SLIDES:
    title: "From Signature Generation to Operational Verification"
    target: https://datatracker.ietf.org/doc/slides-pqws-11-1440-facti/
    author:
    - org: Facti
    date: 2026-10-11
  SIEMENS-SLIDES:
    title: "Challenges in adopting post-quantum"
    target: https://datatracker.ietf.org/doc/slides-pqws-11-1430-siemens/
    author:
    - surname: Railean
      org: Siemens
    date: 2026-10-11

--- abstract
The Internet Architecture Board (IAB) held a workshop on accelerating
the deployment of post-quantum authentication in Prague on 11 and 12
October 2026. At the time of the workshop, post-quantum key
establishment was widely deployed across the Internet, while
post-quantum authentication had seen slower uptake. The workshop brought
implementers, operators, and protocol designers together to identify
what was delaying authentication deployment. This report summarizes the
deployment experience, challenges, and open questions described in the
position papers and workshop discussions. Participants identified
obstacles beyond algorithm standardization, including protocol and
implementation constraints, migration of verifiers and trust anchors,
the costs of approaches that do more than swap algorithms, and diverging
technical and regulatory requirements.

Note that this document is a report on the proceedings of the workshop.
The views and positions documented in this report are those of the
workshop participants and do not necessarily reflect IAB views and
positions.

--- middle

# Introduction

Post-quantum key establishment has moved from standards into deployment.
Post-quantum authentication has not moved nearly as far, and
specification work is no longer the only constraint. In August 2026 the
IAB asked, in its call for papers, for accounts of real experience with
post-quantum authentication, so that the workshop could document what is
blocking deployment and where the open problems are {{ANNOUNCE}}.

The risk of harvest-now-decrypt-later made post-quantum key
establishment a priority: encrypted traffic recorded today can be
decrypted once a sufficiently capable quantum computer exists.
Post-quantum authentication protects against an active attacker able to
forge a signature or credential using such a computer, and nobody is
publicly known to have one yet. Even so, the call for papers described
post-quantum authentication as the harder half of the transition
{{ANNOUNCE}}. A client and a server can negotiate post-quantum key
establishment whenever both are ready. In contrast to confidentiality,
which is usually between peers, authentication has more participants:
the work is spread across certificates, public-key infrastructure,
hardware that holds keys, identity tokens, and firmware and software
signing, with some signatures validated offline or years later
{{ANNOUNCE}}. Certificate authorities, hardware vendors, identity
providers, firmware and software signing teams, and operators of
constrained or long-lived systems all have to change {{ANNOUNCE}}.

The National Institute of Standards and Technology (NIST) standardized
the Module-Lattice-Based Digital Signature Algorithm (ML-DSA) in Federal
Information Processing Standard (FIPS) 204 {{FIPS204}} and the Stateless
Hash-Based Digital Signature Algorithm (SLH-DSA) in FIPS 205
{{FIPS205}}. The Internet Engineering Task Force (IETF) has published
how to use both algorithms in X.509 certificates {{RFC9881}}
{{RFC9909}}. At the time of the workshop, active proposals also
addressed composite signatures, Merkle Tree Certificates (MTCs), and
authentication based on a key encapsulation mechanism (KEM). The
composite signature draft has since been published as an RFC
{{RFC10073}}. The MTC design was under development in the PKI, Logs, and
Tree Signatures (PLANTS) working group when the workshop met. The
workshop considered the changes these approaches require from systems in
production {{ANNOUNCE}}.

ML-DSA keys and signatures are far larger than the elliptic-curve keys
and signatures deployed today: an ML-DSA-65 public key is 1,952 bytes
and a signature is 3,309 bytes, against 32 and 64 bytes for Ed25519
{{RFC8032}}. The two public keys and two signatures in a
leaf-and-intermediate certificate chain take 10,522 bytes with
ML-DSA-65, nearly 55 times the 192 bytes they take with Ed25519, before
names, extensions, encoding, transparency information, and protocol
framing are counted. SLH-DSA keys are small, but its standardized
signatures range from 7,856 to 49,856 bytes depending on the parameter
set.

In the QUIC transport protocol {{RFC9000}}, a server that has not
yet validated the client's address may send at most three times what it
has received, which after one minimum-size Initial datagram of 1,200
bytes is 3,600 bytes, and one ML-DSA-65 key and signature already total
5,261 bytes {{FIPS204}}.

Knowing the size of a signature does not establish whether an
application can carry it, that is, fit it into its packets, memory, and
time budgets.

The question behind the workshop was why the post-quantum signature work
the IETF had already published was not yet widely used in production
systems, and what the people designing the proposals still in
development could learn from deployment experience. The workshop sought
accounts from people who had tried, measured, purchased, planned, or
operated some part of that transition. Most of what they described
concerned deployment and operations rather than the specifications
themselves. Among the exceptions that concerned a specification, a
panelist knew of no enrollment protocol that returns a second
certificate for the same request at a later time, which Merkle Tree
Certificates with landmarks need ({{area-mtc}}), and {{RFC9881}} allows
three ML-DSA private-key formats, a choice that some participants
considered too late to reopen ({{area-embedded}}).

No participant reported a security issue in the implementations of
ML-DSA or SLH-DSA, and Ericsson's paper calls the two algorithms the
only mature options for systems that must migrate by 2030 or 2031
{{PAPER-S45}}. For those two dates the paper cites three government
documents: Australian guidance on planning for post-quantum
cryptography, a United States presidential action of June 2026, and a
French guide to cryptographic mechanisms {{PAPER-S45}}. The workshop did
not assess either algorithm's security.

Participants and papers reported
deployment obstacles including FIPS 140-3 validation delays, bans on
exporting or cloning stateful private keys, Public-Key Cryptography
Standards #11 (PKCS#11) without post-quantum support, incompatible
private-key formats, handshakes that exceeded TCP's initial congestion
window, too little device memory to hold and verify certificate chains,
and package clients needing upgrades before signers can switch, all of
which this report discusses under the first two of the four obstacles
that follow ({{stops}}, {{roots}}).

Composites, Merkle Tree
Certificates, and KEM-based authentication, the proposals still in
development at the time of the workshop, each moved cost from one
constraint to another without removing it. The deployment experience
reported at the workshop was evidence for the work on those proposals
rather than direction to it.

Four obstacles came up again and again. First, the new keys and
signatures break old size limits.

Second, participants argued that
verifiers and the roots they trust have to move first and take the
longest to update. John Gray said Entrust had supported replacing a root
using link certificates, in which the old root and the new root sign
each other, for about 20 years and that some clients still did not
implement them. Others described roots that devices must still use to
verify firmware about 20 to 30 years after installation ({{roots}}).
A paper by David Benjamin of Chrome argues that a migration does not offer any post-quantum security until
clients stop accepting classical roots {{PAPER-S46}}, and participants
warned that a verifier trusting both classical and post-quantum roots
remains open to downgrade by an attacker able to forge classical
signatures.

Third, several proposed approaches do more than swap a
classical signature algorithm for a post-quantum one, and each of them
comes with costs.

Fourth, diverging regulatory requirements and
technical constraints are driving different approaches to post-quantum
authentication.

{{themes}} reports the obstacles that deployments encountered
({{stops}}), what has to change first ({{roots}}), four examples of
making post-quantum signatures fit into existing systems and the
trade-offs of doing so ({{fit}}), and where requirements diverge
({{themes-diverging}}). {{areas}} says what stage each deployment area
had reached and which obstacles it encountered. {{conclusions}} lists
statements that the authors selected from the workshop record and the
points on which participants did not agree. {{follow-on}} records what
participants proposed to do next and what some advised against.

A reader new to post-quantum cryptography can start with the terminology
in {{terminology}} and the four subsections of {{themes}}, which can be
read without the rest of the report. A reader with one deployment in
mind can start with Table 1 in {{areas}}, which lists twelve kinds of
deployment, their stages, and their obstacles. An IETF participant can
find the working groups and protocols that the evidence bears on in
{{fit}}. The appendices hold the agenda, including the position-paper
titles.

## Views Expressed in This Report

The views in this report belong to the participants whose experience and
arguments it records. A statement attributed to a speaker describes that
speaker's position, and an anonymous observation describes an account
offered during discussion. Neither establishes agreement among all
attendees or a position endorsed by the IAB. The content comes from the
position papers and slide decks that participants submitted and from
notes taken during the discussions, and the workshop did not validate
it. Participants sometimes supported different approaches because their
systems had different lifetimes or relationships between issuers and
verifiers. Participants with the same kind of system also disagreed, and
the report preserves the questions they left unanswered. The report does
not recommend approaches, select algorithms, or direct IETF working
groups or the Internet Research Task Force (IRTF).

## The Chatham House Rule and Attribution

Day 1 was held under the Chatham House Rule {{CHATHAM-HOUSE}}, so its
discussion appears without names, affiliations, or identifying roles,
even where the published program could suggest a speaker. Day 2 was on
the record, and the report names a speaker only where the workshop notes
do.

Published papers and decks are public, so their authors and
organizations are named for the material cited. A figure from the
discussion is given as approximate, and a figure from a paper or deck
carries its citation. An unattributed remark near a cited paper or deck
should not be read as coming from that document's author or
organization.

## Terminology {#terminology}

Classical and post-quantum
: Classical refers here to widely used public-key algorithms, such as
  RSA and the Elliptic Curve Digital Signature Algorithm (ECDSA), that a
  large enough quantum computer could break. {{RFC9794}} calls them
  traditional algorithms and accepts classical as another name.
  Post-quantum algorithms are designed to resist attack by a quantum
  computer, and post-quantum authentication designs are the ways of
  using them that the workshop considered.

FN-DSA
: The Fast Fourier Transform (FFT) over NTRU-Lattice-Based Digital
  Signature Algorithm, derived from Falcon, which NIST has selected for
  FIPS 206 but not yet finalized.

Parameter sets
: ML-DSA-44, ML-DSA-65, and ML-DSA-87 are the three standardized
  parameter sets, for NIST security categories 2, 3, and 5, and keys and
  signatures grow with the number. NIST defined the categories in its
  call for proposals {{NIST-PQC-CFP}}, and FIPS 204 claims each
  parameter set to be at least as secure as a generic block cipher with
  a prescribed key size or a generic hash function with a prescribed
  output length {{FIPS204}}. SLH-DSA has several parameter sets that
  trade signature size against signing time.

Stateful hash-based signatures
: Leighton-Micali Signatures with the Hierarchical Signature System
  (LMS/HSS) and the eXtended Merkle Signature Scheme (XMSS), specified
  in {{RFC8554}} and {{RFC8391}} and approved, with restrictions, in
  NIST Special Publication (SP) 800-208 {{SP800-208}}. Their private key
  carries signing state that must never be reused.

Hardware security module (HSM) and PKCS#11
: An HSM holds signing keys in hardware. Public-Key Cryptography
  Standards #11 (PKCS#11) is the interface standard maintained by the
  Organization for the Advancement of Structured Information Standards
  (OASIS). Applications use it to access those keys.

Relying party and verifier
: The party that checks a credential or signature before acting on it,
  as a browser checks a server's certificate. The report uses verifier
  for software that checks signatures generally and relying party where
  PKI terms apply.

Root and trust anchor
: A public key, usually in a root certificate, that a verifier accepts
  without further proof. Everything a PKI authenticates chains to one.

Certificate chain
: A subject's certificate together with the intermediate certificates
  that connect it to a trust anchor. A TLS server sends the chain and
  the client checks it.

Certificate Transparency (CT) and transparency log
: A public, append-only log of issued certificates, which monitors check
  for certificates a CA should not have issued. The MTC design builds
  such a log into issuance, in private PKIs as well as public ones, and
  stores each public key as its hash.

Hybrid and composite
: A hybrid combines a classical and a post-quantum algorithm, for
  signatures, KEMs, or certificates. A composite is the hybrid that
  binds the two into one signature or one KEM at the cryptographic
  layer. Other hybrids carry two separate signatures or two separate
  certificates. {{RFC9794}} defines these terms for the IETF as PQ/T
  hybrid and PQ/T composite, and this report shortens them to hybrid and
  composite. The report also records one question about a combination of
  two post-quantum algorithms, which these terms do not cover
  ({{area-identity}}).

Merkle Tree Certificate (MTC)
: A certificate design under development in the IETF PLANTS working
  group {{I-D.ietf-plants-merkle-tree-certs-07}}, described here as it
  stood in October 2026. The issuing CA logs a batch of certificate
  contents, with each public key replaced by its hash, and signs the
  head of the resulting tree. In its standalone form, a certificate
  carries the subject data and public key, an inclusion proof, and the
  CA's signature over the tree head, so one signature covers a batch.

Landmark and standalone certificate
: A landmark is a tree head that relying parties receive in advance,
  through an update channel, every few hours. A relying party holding
  the corresponding landmark can accept the certificate data, public
  key, and inclusion proof without the full signature, which is what
  makes MTCs small. A certificate in that form is called
  landmark-relative, and it is usable only with a relying
  party that has the up-to-date predistributed log information
  {{I-D.ietf-plants-merkle-tree-certs-07}}. A standalone certificate
  carries the full signature and is the fallback when the relying party
  has no usable landmark.

Enrollment protocols
: The protocols through which a subscriber obtains a certificate from a
  CA, such as the Automatic Certificate Management Environment (ACME)
  {{RFC8555}} on the web and, in enterprise and device deployments,
  Enrollment over Secure Transport (EST) {{RFC7030}}, the Simple Certificate Enrolment Protocol (SCEP) {{RFC8894}}, and the
  Certificate Management Protocol (CMP) {{RFC9810}}.

Merkle Tree Ladder (MTL)
: Verisign's design for batching DNS Security Extensions (DNSSEC)
  signatures when a zone is provisioned. Records are signed under a tree
  and a response carries an inclusion proof. The base draft sends the
  full ladder signature with every response, and an optional Extension
  Mechanisms for DNS (EDNS(0)) signal lets a resolver that already holds
  the ladder receive the inclusion proof alone.

KEM-based authentication
: Authenticating a peer during a handshake by its ability to decapsulate
  under a KEM key, in place of a signature. It saves bytes and, as
  participants noted, it is repudiable: a transcript is no evidence to a
  third party that the peer took part.

Operational technology (OT)
: Industrial, vehicle, medical, and similar systems with long service
  lives and limited update paths.

Link certificate
: A certificate through which the old root signs the new one, or the new
  root signs the old one {{RFC9810}}.

GREASE
: Generate Random Extensions And Sustain Extensibility. Reserved values
  that TLS implementations send at random, so that peers and middleboxes
  cannot assume a fixed set {{RFC8701}}.

Module validation
: Validation of a cryptographic module against FIPS 140-3 {{FIPS140-3}}
  by the Cryptographic Module Validation Program (CMVP), which NIST runs
  with the Canadian Centre for Cyber Security.

# The Workshop

The workshop ran in Prague on 11 and 12 October 2026. The Czech
Technical University hosted Day 1 in person under the Chatham House
Rule, and Cisco Prague hosted Day 2 on the record, with remote
participation through Webex. The IAB published the call for papers on 21
August 2026 {{ANNOUNCE}}. Nick Sullivan and Yaroslav Rosomakho
co-chaired the workshop, and they published a post about it on the IETF
blog on 27 August 2026 {{CHAIRS-POST}}. Attendance was by invitation,
based on position papers and short statements of interest, and the
public materials contain 22 position papers {{ANNOUNCE}} {{MATERIALS}}.
{{pc}} lists the Program Committee.

Day 1 had three sessions, on national ID and digital identity from
standards and policy to cards already in use, on performance and
embedded systems, and on code signing, keys, and hardware.

The Day 2 network layer and DNS session examined how post-quantum
signatures fit DNSSEC, routing security, device identities, and optical
links. Participants in the MTC/PLANTS roundtable discussed prepared
questions about operating Merkle Tree Certificates at scale
{{PAPER-S32}} {{PAPER-S26}}. The Web TLS session examined migration from
classical certificates without breaking the servers and clients that
move last. The enterprise deployment and root migration session covered
roots, credentials, and signing policy across clients that update
unevenly and hardware that cannot change.

# Four Obstacles to Deploying Post-Quantum Authentication {#themes}

## What Deployments Ran Into {#stops}

Post-quantum keys and signatures are a different size class from the
ones they replace. An ML-DSA-65 signature is 3,309 bytes, whereas an
Ed25519 signature is 64 bytes {{PAPER-S38}}. Participants reported where
the difference causes trouble: in handshakes, in signed requests and
tokens, on constrained devices, and in archives.

### Handshakes {#stops-handshakes}

In a handshake, larger certificates and signatures mean more packets.
Participants explained that a first flight of handshake messages larger
than TCP's initial congestion window costs a round trip, and that the
more data a flight carries, the more it is exposed to loss.
While for some participants' deployments additional round trips were not a primary concern, key and certificate size generally, and handshake round trips specifically, were a common recurring theme throughout the workshop.

Asked about
middleboxes that may fail even when the client and server work, one
participant replied that the network is out to get you, and listed where
else such size limits apply: maximum segment size clamping, DNS message
sizes, network-access authentication, low-power radios, and stateless
first flights. One specific example is the Client-Cert and Client-Cert-Chain HTTP headers defined in {{RFC9440}}, which run into a problem when web servers
commonly limit HTTP headers to 8 KiB.

A paper by Tirumaleswar Reddy.K of Nokia and Hannes
Tschofenig of the University of the Bundeswehr Munich adds a case in
which size causes failure and not only delay: in the Internet Key
Exchange Protocol Version 2 (IKEv2) and the Extensible Authentication
Protocol (EAP), a larger certificate chain can make the whole exchange
fail. The paper explains that when one fragment is lost, IKEv2
retransmits the whole fragmented message after the retransmission timer
expires, and that existing EAP implementations limit how much
certificate data they can carry {{PAPER-S44}}.

Cisco's slides describe a simulation of software-defined wide area
network (SD-WAN) control connections in which 16.3% of ML-DSA-87
handshakes at 3% packet loss took more than 5 seconds over Datagram
Transport Layer Security (DTLS) 1.2 {{RFC6347}}, against 0.2% over DTLS
1.3 {{RFC9147}} {{CISCO-SDWAN-SLIDES}}. The presenters attributed the
difference to DTLS 1.2 retransmitting a whole flight of handshake
messages when one datagram is lost, and proposed moving to DTLS 1.3
before changing credentials. A participant asked whether retransmission
timers were driving the result. The presenters replied that the initial
timer was about one second and that they would look at tuning.

One participant said in the Day 2 network layer and DNS session, "Please
don't do DTLS 1.2 and PQ." Anyone deploying it, the same participant
said, would be the only one doing so and would maintain it forever.

### Requests and Tokens {#stops-requests}

The UK Government Digital Service (GDS) measured the data its systems
send during a typical identity proofing and verification journey. It
rose from 6.7 kilobytes (KB) to 44.5 KB with ML-DSA-65 and the
Module-Lattice-Based Key-Encapsulation Mechanism (ML-KEM) parameter set
ML-KEM-768, and to 56.7 KB with X-Wing and ML-DSA-65/ES256
{{PAPER-S22}}.

A signed OAuth request passed by value in a URL grows
with its signature, and the GDS paper lists Amazon Web Services (AWS)
URL limits of 8 or 10 kibibytes (KiB) for API Gateway, 8 KiB for
CloudFront, and 16 KiB for Application Load Balancer request lines.
Pushed Authorization Requests {{RFC9126}} and other ways of passing the
request by reference ease those limits, though the paper notes that they
bring security and migration questions of their own {{PAPER-S22}}.

At the time of the workshop, identity deployments that could not depart
from published specifications were waiting for post-quantum support in
JSON Object Signing and Encryption (JOSE), OAuth, and the OpenID
conformance suites ({{area-identity}}). Some arguments have been made that
the typical 15-minute lifetime of authentication tokens makes them a less urgent priority for post-quantum migration, but one participant called the short
lifetime of a token a distraction: what matters is how long the signing
key is used and how long verifiers accept signatures from it, an observation analogous to the one made for the Web PKI in {{PAPER-S46}} that a verifier only gains post-quantum security once it no longer trusts any classical trust anchors.

### Devices and Archives {#stops-devices}

In PQShield's example, an ML-DSA-87 certificate chain, its handshake
signature, and working copies used about 26.5 of a constrained device's
30 KiB of random-access memory (RAM), before any memory for the
handshake, the cryptographic code, or the application
{{PQSHIELD-SLIDES}}. Ericsson's John Mattsson put a mutually
authenticated exchange, even with KEM-based authentication and FN-DSA,
at about 3,000 bytes for radios that send perhaps a few hundred bytes
per hour. For an archive, Aleutian AI's paper calculated that a million
records would carry 3.31 GB of ML-DSA-65 signatures, against about 64 MB
for raw P-256 signatures {{PAPER-S38}}.

Participants reported that an algorithm's speed on a processor did not
predict what it would cost inside an application. One participant said
that in signature validation the size of the key dominates, and not the
arithmetic. Aleutian AI's randomized rerun did not reproduce the signing
gap that its paper had reported between ML-DSA-65 and Ed25519 calls to a
cloud key management service, a median of 266.6 against 245.4
milliseconds, or about 8% of the ML-DSA-65 call {{PAPER-S38}}: the
paired median difference was +1.2 milliseconds, with a 95% confidence
interval of -1.5 to +4.9 milliseconds {{ALEUTIAN-SLIDES}}.

### Validation, Interfaces, and Formats {#stops-validation}

Participants put FIPS 140-3 validation at about two years on average
from laboratory work to a CMVP certificate, so a product meant for a
2030 deployment has to enter validation around 2028. For stateful
hash-based signatures, participants said the ban in NIST Special
Publication (SP) 800-208 on reusing signing state and on exporting or
cloning the private key was an obstacle to HSM backup, clustering, and
decades-long roots. Some wanted smaller SLH-DSA parameter sets because
this stateless scheme avoids the state problem ({{area-code}}).

Despite documents such as {{RFC9794}} helping to standardize terminology,
vendors' marketing materials continue to perpetuate confusion by using inconsistent terminology.
On Day 2, one participant said that one HSM vendor uses the term "quantum-ready"
for a product that offers post-quantum services externally and
"quantum-secure" for one that is post-quantum throughout its stack, especially for internal security mechanisms, that when every vendor defines such words to fit its own product the result is "marketing by obscurity", and that a terminology draft could help. In
the Day 2 wrap-up, a participant asked what it means for an HSM to be
ready for post-quantum cryptography and was not sure which organization,
if any, the question belonged to.

When PKCS#11 did not yet support new algorithms, vendors shipped their
own interfaces and integrators re-implemented against each one,
participants reported.

Aleutian AI's Go, Python, and JavaScript
verifiers disagreed on the signed bytes of the same record, down to the
escaping of characters such as the ampersand, and it moved its records
to a typed, length-prefixed encoding {{ALEUTIAN-SLIDES}}.

Zscaler's
paper asks for the 32-byte seed as the stored and exchanged form of the
ML-DSA private key {{PAPER-S21}}, the form {{RFC9881}} recommends.
Chainguard's paper reports that Go and the Go Cryptographic Module
serialize ML-DSA and ML-KEM private keys as seeds, while Chainguard's
FIPS provider for OpenSSL 3.6 imports only the semi-expanded form.
Without a fallback that Chainguard added, binaries enabling the provider
would have crashed {{PAPER-S49}}.

Gray said that in one instance where Entrust's TLS stack did not support ML-DSA,
Entrust implemented post-quantum client authentication in the application layer
carried over classical TLS, at a cost in identity and key-management
complexity. Asked what was given up and whether the design was written
down, Gray said a channel-binding-style policy checks that the names match, and that the design uses no exported authenticators and is written down only in the product.
Gray said the workaround was not what Entrust had wanted.
There were discussions around why the exported authenticator mechanism for TLS {{RFC9261}} is not used for cases like this, with several participants expressing
opinions that this mechanism forwards complex authentication and identity handling
to application developers who often do not understand the implications.

### AI Coding Agents {#stops-agents}

Artificial intelligence (AI) coding agents came up on both days as an
unexpected cause of divergence between implementations. Participants
said that an agent tends to re-implement cryptography where it should call a library, which works against crypto agility, the ability to
change algorithms later. They suggested scanning pull requests for ad
hoc cryptography, centralizing cryptographic interfaces, and putting
rules into the coding agents. They also wanted guidance that an agent
could find and read, and named the Post-Quantum Use In Protocols (PQUIP)
working group as the existing IETF venue for implementation guidance.
One participant cautioned that an agent goes to whichever source ranks
best in search. Participants wondered whether this was a problem that could be raised with frontier model vendors as a candidate for guardrails.

## Roots and Verifiers First {#roots}

Participants argued that verifiers and the roots they trust have to move
first and take the longest to update. Benjamin's paper argues that a
client is protected only when it stops accepting classical roots
{{PAPER-S46}}.

### Verifiers {#roots-verifiers}

Participants argued that a signer cannot switch until the verifiers that
check its signatures can. In a negotiated protocol such as TLS, a server
can hold classical and post-quantum certificates and give each client
the one it understands. Firmware, cards, and documents give the signer
no such choice. Even in the Node.js package manager ecosystem, which
represents a relatively easy-to-update environment, npm's paper says the
registry would probably wait at least 12 months after publishing post-quantum-capable npm clients for people to adopt them before it begins offering post-quantum signed packages {{PAPER-S15}}. D-Trust put reader PKIs and backends ahead of identity cards in its migration
order {{DTRUST-SLIDES}}.

The previous algorithm transition is still incomplete. One participant
said Let's Encrypt still issues certificates for RSA keys from its RSA
hierarchy and certificates for ECDSA keys from its ECDSA hierarchy,
because some clients cannot validate ECDSA. Issuing certificates for RSA
keys from its ECDSA hierarchy, the same participant said, "would break
more than 1% of our customers," a breakage rate that is generally considered
unacceptable.

### Root Rollover {#roots-rollover}

When the old classical root vouches for a new post-quantum root, trust
still rests on the algorithm being retired. Each verifier trusts a root
key it was given at manufacture or installation, and a new root can be
introduced by having the old root sign it, so that clients that already
trust the old root accept the new one.

Viktor Dukhovni of OpenSSL knew of no client
that imported a new X.509 root because the old root certified it, and
said X.509 has no equivalent of {{RFC5011}}, under which a DNSSEC
validator waits through an add hold-down of 30 days or the key set's
original time to live, whichever is longer, before adopting a new trust
anchor that the current one has signed. Gray said not every client
implemented the link certificates Entrust had supported for about 20
years, and his alternative was a parallel post-quantum PKI followed by
an operation to move users to it.

One participant said, "The thing that
you're rooting is the thing that's about to die." Clients update their
trust anchors at different times, the same participant added, so there
is no flag day on which everyone can switch.

Cross-signing as a migration mechanism for TLS, as when the old root certifies
the new one, also depends on the server sending each client a chain that
client can verify.
A paper by Panos Kampanakis of AWS and Dukhovni reports tests in which OpenSSL,
s2n-tls, and nginx (using OpenSSL) each chose a chain by the public key
of the leaf certificate and did not honor the signature algorithms the
client advertised for the certificates above it, so a client that
advertised only ECDSA could be sent a post-quantum intermediate
{{PAPER-S23}} ({{area-enterprise}}), indicating that cross-signing was not a reliable migration mechanism for TLS in those tests.

### Long-Lived Devices {#roots-devices}

Devices that stay in service for decades are the hard case. Participants
described operational technology in which a root installed today must
still verify firmware about 20 to 30 years from now, and said that
post-quantum trust anchors should reach verifiers early, because a trust
anchor delivered later under a classical signature can be forged. One
participant said a high-value key such as a root of trust may be the
first one attacked, because one forged root unlocks a fleet. Netflix's
paper calls attacks of this kind forge-later attacks, "where attackers
use quantum computing to forge authentication in systems that rely on
long-term trust" {{PAPER-S17}}.

Two hardware vendors had shipped firmware signing that combines a
classical signature with LMS. In the Day 2 enterprise session, one said
it had chosen the design several years ago for longevity and defense in
depth, and the roots in its personal computers and printers cannot
change. For the other, retiring the classical signatures takes planned
releases and field updates, which some of its customers do not allow.

For devices that would need replacement to support post-quantum
authentication, participants proposed segmenting them and treating their
traffic as cleartext while protecting upgraded segments against
downgrade. Participants also debated whether state services still
reached over TLS 1.0 and 1.1 could require newer protocols without
cutting off users whose clients cannot be upgraded ({{area-web}}).
This general paradigm of allowing vulnerable legacy devices to continue
operating and being served content in a sandbox where their compromise
cannot harm either server infrastructure or upgraded devices is
desirable but often highly difficult to achieve.

### Definition of Done {#roots-done}

A new root protects a deployment only when verifiers stop accepting the
old one. Participants warned that a verifier that trusts both classical
and post-quantum roots is still open to downgrade by an attacker able to
forge classical signatures. Participants proposed using both classical
and post-quantum signatures for a time, distributing verification policy
over a fast channel whose mechanism they left open, and then making
post-quantum verification authoritative. They also considered retiring old clients outright in an emergency.

Benjamin's paper states the goal: an active attacker with a quantum
computer must not be able to intercept connections between updated
clients and updated services. If that is not achieved, the paper says,
"PQ certs just waste bytes." The paper argues that the attacker chooses
which certificate to present, so a client that would accept a forged
classical certificate is exposed whatever the real server has installed,
even when that server has no classical certificate at all {{PAPER-S46}}.

In the analysis in Benjamin's paper, a client cannot require
post-quantum certificates until almost all of the services it talks to
serve one, which leaves a browser's timeline dominated by the slowest
0.01% of supported services. Without a transition designed around that
constraint, the paper warns, meaningful post-quantum authentication
could take a decade or more {{PAPER-S46}}.

The Cisco SD-WAN presenters said the classical certificates built into
their routers at the factory might stay in use alongside post-quantum
ones until about 2035. They agreed that while those certificates are
accepted, an attacker who can forge one could impersonate a controller
and take over the network ({{area-network}}). The paper by Reddy.K and
Tschofenig states the same condition for enterprise and mobile networks:
"A network operator cannot disable the traditional path until every
device that still depends on it has been upgraded, reconfigured, or
retired" {{PAPER-S44}}.

Dennis Jackson of Mozilla and Benjamin disagreed about how a website reaches the
state where its clients no longer accept a classical certificate for it.
Jackson favored PQ-HSTS, a policy the server declares, patterned on HTTP
Strict Transport Security (HSTS) {{RFC6797}}. With it, he said, a service
operator can say the migration is complete once the policy is deployed,
whereas a transition through CAs, as Benjamin proposed, protects a site
only once browsers have removed classical CAs.

Benjamin objected to Chrome deciding which sites went on a PQ-HSTS list,
said the existing HSTS preload list already had a size problem, and
wanted a durable transition underway before PQ-HSTS deployment. His
paper calls PQ-HSTS at most a temporary stopgap {{PAPER-S46}}. In a
separate exchange, he said PQ-HSTS needed an explicit opt-in because a
browser that automatically remembered every server it saw with a
post-quantum certificate would prevent those servers from safely rolling
back. He favored removing classical CA trust at clients, with "PQ opt-out
certificates" in which a post-quantum CA certifies the classical
key of a service that has not moved. Benjamin's paper calls such a
certificate a "downgrade certificate" {{PAPER-S46}}.

Participants warned that when a hash-based signature is added to
identity cards, a legitimate older card and a forged one both lack it,
and did not settle how a verifier could tell the two apart
({{area-identity}}).

## Four Examples of Making Post-Quantum Signatures Fit into Existing Systems, and the Trade-Offs of Doing So {#fit}

Where post-quantum signatures cannot simply replace classical ones
within existing system limits, participants and submitted papers
reported that each approach introduces its own deployment costs. For
Merkle Tree Certificates, the costs include operating shared
infrastructure and keeping the verifier's state current. KEM-based
authentication changes the protocol and credential model. Avoiding
signatures, trimming intermediate certificates, or changing credential
lifetimes requires reworking systems already deployed. Composites and
separate certificates add bytes and validation complexity.

Among the deployments described, D-Trust chose composites {{PAPER-S36}},
two vendors classical-plus-LMS firmware signing, Let's Encrypt a
high-assurance MTC implementation, Facti two independent signatures
under a verification policy {{PAPER-S08}}, Aleutian AI per-record
signing {{PAPER-S38}}, and GDS a purely post-quantum end state
{{GDS-SLIDES}}, while the Cisco presenters proposed a transport upgrade
to DTLS 1.3 before any change of credentials {{CISCO-SDWAN-SLIDES}}, and
Ericsson implemented separate signatures internally for one platform
{{PAPER-S45}}.

The evidence from the workshop is input to work in several IETF groups
and not direction to it. The composite signature draft and the MTC draft
that the call for papers listed among its references were, at the time
of the workshop, documents of the Limited Additional Mechanisms for PKIX
and SMIME (LAMPS) and PLANTS working groups {{ANNOUNCE}}
({{area-enterprise}}, {{area-mtc}}). Participants reported that the
Domain Name System Operations (DNSOP) working group had held its first
interim meeting on post-quantum DNSSEC ({{area-network}}), and named
PQUIP as the existing venue for implementation guidance ({{stops-agents}}). A participant asked about KEM-based authentication
in TLS, Internet Protocol Security (IPsec), and Lightweight
Authenticated Key Exchange (LAKE), with KEM-based authentication also
under consideration for Secure Shell (SSH) ({{fit-kem}}), and
participants in the enterprise session reported web application
firewalls rejecting new values in TLS's signature_algorithms_cert
extension ({{area-enterprise}}).

### Merkle Tree Certificates {#fit-mtc}

Merkle Tree Certificates shrink what goes on the wire through an
optional optimization that avoids sending CA and cosigner signatures
with each certificate, and that optimization depends on an issuance log
that each CA maintains, an inclusion proof in each certificate, and log
information predistributed to relying parties through an update channel
{{I-D.ietf-plants-merkle-tree-certs-07}}. One CA signature covers a
batch of certificates, and a relying party that already holds a recent
landmark can accept a certificate without that signature. Benjamin estimated that Certificate Transparency logs would grow about tenfold with conventional ML-DSA certificates and shrink to about one tenth of their current size with MTCs.

Aaron Gable of Let's Encrypt said Internet-scale deployment is manageable: the design needs few
signatures per second, cheap hashes, and tens of gigabytes of storage
per day. The log, though, needs a single writer holding a tight lock,
because replicas and automatic restarts can sign two conflicting tree
heads and end the log, and Gable said linear tree state conflicts with
many modern deployment practices.

No library yet assembled the MTC
signature block. Participants found few HSMs that sign ML-DSA, fewer
still with the FIPS approval that private-PKI audits may require.

A
panelist knew of no enrollment protocol in which one request yields a second, smaller certificate hours later, as landmarks require, and
Benjamin described the pipeline that must carry more than one
certificate from the CA through ACME clients and serving software into
TLS libraries as under-invested ({{area-mtc}}).

A language model given the MTC draft and the log specifications, Aaron
Gable said, produces a compliant implementation in a few hours, if one
accepts the output. He said Let's Encrypt's four-person team had spent
about five months on an integrated, high-assurance implementation, and
was almost done.

Ericsson's paper says the company would consider MTCs only if they
become broadly available and the performance of conventional ML-DSA
certificates proves problematic {{PAPER-S45}}. Browsers reuse landmarks
across many connections, Dukhovni said, adding that MTC is unnecessary
when neither landmark optimization nor transparency is needed.

Gable said a factory could sign about 100,000 device certificates in one tree, declare a landmark, and give it to the
relying party. But other participants said that their factory setting is extremely unfriendly to batching since devices requiring on-board
private key generation only get milliseconds of connectivity to the
manufacturing infrastructure during which to receive their certificate
and cannot afford to wait for batching. This illustrates that where
MTCs are and are not suitable is an open problem.

For records checked individually, Aleutian AI's paper rejects tree signing because
each check would need a record and an inclusion proof tied to a signed
root {{PAPER-S38}}.

### KEM-Based Authentication {#fit-kem}

In the draft on KEM-based authentication for TLS 1.3, a party proves
that it holds a long-term KEM private key by deriving a shared secret
that its peer encapsulated against the matching public key during the
handshake and sending a Finished message computed using keys derived
from that secret {{I-D.celi-wiggers-tls-authkem}}. The proof exists only
for the peer in that handshake, so it does not authenticate a firmware
image, software package, or archived document that must be verified
independently and offline. KEM-based authentication does not give the
same properties as a signature because it is repudiable, a participant
said.

About fifteen participants said they had considered it for their
products. An Adva presenter reported KEM-based authentication taking up
to about half the time of signatures on optical links, and Ericsson's
paper calls for lightweight KEM- and non-interactive key exchange
(NIKE)-based authentication on constrained Internet of Things (IoT)
radios {{PAPER-S45}}. Participants sought coordination across TLS,
IPsec, LAKE, and SSH.

### Fewer Signatures {#fit-fewer}

Netflix's paper says the move to post-quantum authentication in its
protocols "is not a substitution problem" and describes its work to
reduce the number of signatures it needs. Where non-repudiation is
unnecessary and the threat model permits, Netflix prefers authentication
based on key derivation, with hash-based message authentication codes
(HMAC) or authenticated encryption {{PAPER-S17}}. Asked on Day 2 what
that change cost, Netflix's Ian McDiarmid-Sterling said it meant losing
a uniform story: signing everything had let Netflix treat every type of
device the same way. Participants named other costs of symmetric
authentication: a service that reads a token's claims may not be trusted
with the key that checks them, pre-shared keys are hard to provision,
and at least one country's migration regulation rejects symmetric-only
authentication ({{area-enterprise}}).

Cisco's paper proposes that an SD-WAN handshake send a short reference
instead of a certificate chain, because the controller already
distributes a file to every router before any handshake and the same
channel can carry intermediates and trust anchors {{PAPER-S31}}.
Aleutian AI's paper asks for a cloud key-service call that signs many
messages under one key version, since each record now costs one call
{{PAPER-S38}}.

### Composites {#fit-composites}

Composites make the opposite move, buying two signatures as insurance
against one component failing. Participants described them as the answer to distrust of the new cryptography, where other hybrids aim at a
smoother transition. A participant asked whether a PKI could fall back
to classical cryptography if the post-quantum half broke, and if it
could not, why it would keep a composite after a quantum computer broke
the classical half.

One participant answered that hybrids give operators time to react, and
that the concern was not only the mathematics but immature
implementations with severe bugs, of the kind that had already affected
keys generated by a Trusted Platform Module. The same participant did
not consider hybrids necessary for web authentication, and wanted them
for document signing and European legal signatures. Another participant
said composites "turn a zero-day into a 20-day" and later, on document
signing with smart cards, said that employees can get new ID badges in a
month, not in three hours, and that about a month or two with
known-broken keys might be the practical window.

In a public PKI, where relying parties, CAs, and subjects are distinct,
a participant considered a different failure likelier: a wrong judgment
about whom to trust, for which there is no hybrid remedy unless two CAs
attest to the same thing.
Ericsson's paper objects that composites "move
complexity from the protocol layer into the PKI" {{PAPER-S45}}. Mattsson
said that Ericsson had been offered two vendors' implementations that
used separate signatures but did not verify both components.

D-Trust chose composite KEMs and signatures for modularity, reuse, and
harmonized certification {{PAPER-S36}}. Facti put two independent
signatures under a verification policy that still had to specify whether
both must validate and what happens without post-quantum support
{{FACTI-SLIDES}} {{PAPER-S08}}.

## Diverging Standards {#themes-diverging}

Policy, particularly on composites and other hybrids, but also in some cases
on pure algorithms and parameter sets, is splitting by jurisdiction.
Some governments insist on Brainpool curves in composites, participants
said, and government advice was binding in some countries and only
guidance in others. Asked on Day 1 whether any rule required hybrids or
forbade them, participants answered that no regulation clearly mandated
either and that even the United States position was unclear. They
described European rules under which a combination must be as strong as
its strongest component, a requirement some composites do not meet.
Under those rules, deprecating one component may invalidate the
composite.

On Day 2 the question was put directly: what does the
European Union's Agreed Cryptographic Mechanisms (ACM) text require when
one component of a composite is deprecated? A composite proponent said
the combination keeps the security of one component, and a participant
said that is the current text. Another called the text vague. A speaker
called it "very clear", said it requires an exception for anything else,
and questioned whether 27 member countries would agree. One suggestion
was to ask the authors what they intended.

In a later exchange on
document signing, a participant said that authorities decide what
remains acceptable, and that one health infrastructure meant to move
from RSA-2048 to RSA-3072 years earlier had moved only in 2026.

Netflix's McDiarmid-Sterling said that divergent standards are the problem,
that regulatory regimes may not overlap, and that the United States
National Security Agency (NSA) says no hybrid while somebody else
requires it. A participant said industry wants fewer options, because a
vendor that serves many countries faces high costs from conflicting
policies. McDiarmid-Sterling said the aim should be convergence even if
governments diverge. On Day 1, one participant had warned of a
combinatorial explosion, in which each jurisdiction's combination of
algorithms needs its own key hierarchy. In the Day 2 enterprise session,
one of the vendors that had shipped firmware signing with a classical
signature and LMS said pressure against hybrids could make its design,
which it called conservative, harder to continue.

Other sections record further rules that participants raised: FIPS 140-3
module validation and the SP 800-208 restrictions on stateful keys
({{stops-validation}}), an eIDAS 2.0 that was still classical
({{area-identity}}), at least one country's rule against symmetric-only
authentication ({{fit-fewer}}), and audit criteria that list no
post-quantum algorithm ({{area-mtc}}). Asked what moves an organization
that acts only on a regulatory deadline, participants pointed to
post-quantum requirements in procurement contracts ({{area-code}}).

# Where Each Area Stood {#areas}

Each subsection describes its area as of October 2026 and closes with a
list of main points from its presentations and discussion.

Table 1 gathers what participants and papers reported about twelve kinds
of deployment, a finer division than the seven subsections of {{areas}},
with the stage each had reached and the obstacles that complicated,
slowed, or prevented it. In the table, Production means in use in a
shipped product or a live service, Prototype means built or measured and
not yet in service, Plan means announced and not yet built, and None
means that no deployment at any of these stages was reported in the
session on that area, and the cell says what was reported instead.

| Area | Where it stood | Obstacles to deployment |
|---|---|---|
| Per-record archive signing | Production: ML-DSA-65 on every record since August 2026 through a cloud key management service {{ALEUTIAN-SLIDES}}, with software-protected keys {{PAPER-S38}} | Signature storage and one service call per record {{PAPER-S38}} |
| Hardware roots and firmware | Production: firmware signing with classical-plus-LMS keys shipped by two vendors, one of them in personal computers and printers whose roots cannot change ({{roots}}) | Key-handling rules for stateful signatures in clustered HSMs, the validation queue, devices in service for about 20 to 30 years ({{area-code}}) |
| Package signing | Plan: verifiers first, probably at least 12 months before the registry offers post-quantum content {{PAPER-S15}} | Client uptake before signers can change |
| Continuous integration and delivery (CI/CD) signing | Prototype: 0.56 seconds per build in the one configuration the paper evaluated, for manifest generation, two independent signatures, and bundling {{PAPER-S08}} | Pre-standard Dilithium and an undefined verification policy {{FACTI-SLIDES}} |
| Identity providers | Prototype: measured egress and a post-quantum end state {{PAPER-S22}} {{GDS-SLIDES}} | JOSE and OAuth changes, conformance suites without post-quantum cases, URL limits ({{area-identity}}) |
| National identity cards | Prototype: hybrid card with authenticated KEMs on constrained chips {{PAPER-S36}} | Certification and jurisdiction rules, with eIDAS 2.0 and the European Digital Identity Wallet still classical ({{area-identity}}) |
| Web PKI | Prototype: Let's Encrypt's high-assurance MTC implementation nearly complete after about five months ({{area-mtc}}), alongside Chrome's roadmap {{PAPER-S46}} | The pipeline from CA to TLS library, logs, landmarks, monitoring tools |
| DNSSEC | Plan: a first DNSOP interim meeting held, an MTL-signed test server planned ({{area-network}}) | Resolver behavior unmeasured |
| Enterprise PKI | None in the enterprise session. Chainguard's paper reports a private ML-DSA-87 CA in operation {{PAPER-S49}}. Classical root rollover shipped for about 20 years, and post-quantum client authentication moved into the application layer ({{area-enterprise}}) | Clients that do not implement rollover, TLS stacks without ML-DSA |
| Embedded verification | Prototype: an example RAM budget, about 26.5 of 30 KiB for an ML-DSA-87 certificate chain, the CertificateVerify signature, and secure working copies {{PQSHIELD-SLIDES}} | The minimum verification stack unmeasured ({{area-embedded}}) |
| HSMs and PKCS#11 | Production: vendor-specific interfaces in the field ({{area-code}}) | Interface lag, validation, no shared meaning of "PQC-ready" (ready for post-quantum cryptography) ({{stops-validation}}) |
| OT and long-lived devices | None: Siemens's slides describe isolated networks and state a requirement for hash-then-sign {{SIEMENS-SLIDES}} | Roots that verify firmware for about 20 to 30 years, devices that cannot change, verification without a network ({{area-code}}) |
{: title="Where each area stood in October 2026, as participants and papers reported"}

## National Identity and Identity Providers {#area-identity}

Participants reported that JOSE work was finishing, OAuth required code
changes, OpenID conformance suites lacked post-quantum cases, and eIDAS
2.0 and the European Digital Identity Wallet were still classical. Asked
whether short-lived OAuth tokens shortened migration, a participant
replied that token lifetime is a distraction because the timeline
depends on how long the signing key is used and how long verifiers
accept it.

GDS measured an identity-provider prototype and set a purely
post-quantum end state for GOV.UK One Login {{PAPER-S22}}
{{GDS-SLIDES}}. For the German identity-card prototype, D-Trust's paper
describes hybrid authenticated KEMs on constrained chips {{PAPER-S36}},
and D-Trust's deck specifies migration of reader PKIs and backends
before cards {{DTRUST-SLIDES}}.

The data GDS's systems send during a typical identity proofing and
verification journey rose from 6.7 KB to 44.5 KB with ML-DSA-65 and
ML-KEM-768, and to 56.7 KB with X-Wing and ML-DSA-65/ES256
{{PAPER-S22}}. A signed OAuth request passed in a URL grows with its
signature, against AWS limits of 8 KiB or 10 KiB for API Gateway, 8 KiB
for CloudFront, and 16 KiB for Application Load Balancer request lines.
GDS's paper names Pushed Authorization Requests {{RFC9126}} as one way
to pass the request by reference, with security and migration questions
of its own {{PAPER-S22}}.

The paper from the UK's GDS also reports millions of internal verifiable credentials
that needed safe re-signing with zero downtime {{PAPER-S22}}.

Where a hash-based signature is added to identity cards, participants
left open how a verifier could tell a legitimate older card from a
forged one, since both lack the added signature, and suggested
issuance-date cutoffs and physical features. They also left open whether
credentials should become purely post-quantum or remain hybrid and how
deprecating one component affects a composite's acceptance. A question
about whether composites of two post-quantum algorithms would follow got
no definite answer.

Participants reported that composites had not yet
been certified. They said that some governments insist on Brainpool
curves rather than P-256 in composites, and that European rules require
a combination to be as strong as its strongest component. One
participant warned that each jurisdiction's combination could require
its own key hierarchy.

- Participants reported that identity-provider migration depended on
  JOSE, OAuth, and post-quantum conformance tests.
- In GDS's prototype, the data sent during one identity journey grew
  from 6.7 KB to 44.5 KB with ML-DSA-65 and ML-KEM-768 {{PAPER-S22}}.
  Signed requests faced URL limits as low as 8 KiB in AWS services.
  Millions of existing credentials also needed re-signing with zero
  downtime {{PAPER-S22}}.
- Participants left open how a verifier distinguishes a legitimate older
  card from a forged one when both lack the added post-quantum
  signature.
- Participants reported that composites had not yet been certified, and
  left open whether deprecating one component would invalidate the
  combination.
- With eIDAS 2.0 and the European Digital Identity Wallet still
  classical, participants said crypto agility, the ability to migrate
  again, should be strongly considered.

## Constrained Devices and High-Volume Signers {#area-embedded}

In PQShield's example, an ML-DSA-87 certificate chain, its handshake
signature, and working copies used about 26.5 of a constrained device's
30 KiB of RAM, before any memory for the handshake, the cryptographic
code, or the application {{PQSHIELD-SLIDES}}. Per-record archive signing
was already in production: Aleutian AI had signed every record with
ML-DSA-65 through a cloud key management service since August 2026
{{ALEUTIAN-SLIDES}}. Zscaler measured a roughly fourfold spread in
throughput between the fastest and slowest ML-DSA implementations on the
same processor, in the median case {{PAPER-S21}}.

In signature validation, one participant said, key size rather than math
dominates CPU cost. The minimum MTC verification stack and trust-store
loading costs remained unmeasured. Participants asked for
whole-operation benchmarks that separated reused keys from single-use
keys, and explained that a first flight larger than TCP's initial
congestion window adds a round trip and exposes more handshake data to
loss.

Aleutian AI's paper calculates totals for a million records: 0.78 GB for
776-byte record bodies, 3.31 GB for 3,309-byte ML-DSA-65 signatures (4.3
times the record size), and about 64 MB for raw P-256 signatures
{{PAPER-S38}}. Google Cloud Key Management Service (KMS) exposed the
deployment's ML-DSA-65 signing keys at the SOFTWARE protection level, so
Aleutian AI kept the deployment at software protection and documented
that module-level limitation in its assurance statement, and each record
required one service call {{PAPER-S38}}. The paper rejects tree signing
for archives checked one record at a time because each check would need
an inclusion proof {{PAPER-S38}}.

Zscaler's slides say of its proxy, "Every inspected transaction costs us
one or two signatures": a CertificateVerify signature toward the client
on every full handshake and a signature with its issuing CA key on a
leaf certificate for each new destination. The proxy also verifies the
origin's certificate chain and CertificateVerify {{ZSCALER-SLIDES}}.

Zscaler's paper argues that the stored and exchanged ML-DSA private key
should be the 32-byte seed {{PAPER-S21}}. The X.509 conventions in
{{RFC9881}} recommend the seed and allow three private-key formats: the
seed, the expanded key, or both. Participants favored the seed form, and
some said the ML-DSA encoding question was too late to reopen, while
FN-DSA's could still be settled.

On the first attempt, Aleutian AI's Go, Python, and JavaScript verifiers
agreed on ML-DSA-65 signature verification. They then disagreed on the
signed bytes of the same record over JSON key order, Unicode
normalization, number and timestamp representation, and the escaping of
characters such as the ampersand {{PAPER-S38}} {{ALEUTIAN-SLIDES}}. The
paper says, "A canonical form, once signed into an archive, becomes part
of the protocol", and lists what changing that form then requires:
version dispatch, lockstep verifier releases with cross-language test
vectors, and a shadow period before producers switch encodings
{{PAPER-S38}}.

Participants reported that AI coding agents worsened divergence by
writing ad hoc cryptography instead of calling libraries.
The primary concerns were that this would lead to a lack of future cryptographic agility, and that ad hoc implementations, even if produced by a top-tier coding agent, would likely lack the side-channel protections of a rigorously developed implementation. They wanted
pull-request scanning alongside guidance that coding agents could read.
Citing the move from SHA-1 to SHA-2, participants suggested that
migration guidance in general state what a system that wants to
transition should know rather than set a mandated date.

- On a constrained device, an ML-DSA-87 certificate chain, its handshake
  signature, and working copies took about 26.5 of 30 KiB of
  random-access memory before accounting for the handshake,
  cryptographic code, or application {{PQSHIELD-SLIDES}}.
- One million 776-byte records required 3.31 GB of ML-DSA-65 signatures
  against 0.78 GB of bodies and about 64 MB for P-256, plus one cloud
  KMS call per record {{PAPER-S38}}.
- Participants reported that the speed of a primitive did not establish
  whole-operation costs for proxies or constrained verifiers.
- Aleutian AI's slides report that verifiers in different languages
  disagreed on JSON key order, Unicode normalization, and character
  escaping {{ALEUTIAN-SLIDES}}.

## Code Signing, Keys, and Hardware {#area-code}

Firmware signing had shipped, while package signing remained a plan and
build signing a prototype. Participants described firmware signing with
classical-plus-LMS keys shipped by two vendors, and vendor-specific HSM
interfaces already in use.

The paper from GitHub, which operates npm, says npm would like to offer
post-quantum package signatures by 2030. Of roughly 45,000 packages
published to npm on a given day, 18,000 carry signatures made through
the Sigstore public good instance, and the paper says PyPI, Maven
Central, Homebrew, and RubyGems use a similar system {{PAPER-S15}}. The
paper lists what has to be in place first: vetted ML-DSA-65
implementations in JavaScript, Python, Java, Ruby, Rust, and Go, so that
clients can verify each other's content, a finished Sigstore bundle
format that offers post-quantum bundles alongside classical ones, and a
way to tell clients which algorithms to sign with and which to accept
for packages published at different times. A major version of the npm
client is typically released every 18 months. The plan put verifiers
first: the registry would probably wait at least 12 months for people to
adopt a client that verifies post-quantum signatures before it offers
post-quantum content {{PAPER-S15}}. The paper also lists gaps for
end-to-end support: post-quantum support in the OpenID Connect (OIDC)
tokens through which build systems identify themselves, and hardware key
devices with post-quantum support for the root of trust, which the paper
wants reasonably priced and widely available {{PAPER-S15}}.

In the one configuration its paper evaluated, Facti's prototype added
0.56 seconds per build for manifest generation, two independent
signatures, and bundling, against builds that lasted minutes
{{PAPER-S08}}. Facti's slides describe the prototype, which uses
pre-standard Dilithium and not standardized ML-DSA, as experimental and
not ready for production {{FACTI-SLIDES}}.

Chainguard's paper reports that the company made its own software ML-DSA
capable end to end over the summer of 2026 and then could not put an
ML-DSA certificate on a managed cloud endpoint. As of September 2026,
the paper says, no public CA would issue an ML-DSA certificate and none
of the four cloud providers it names had a managed load balancer that
would terminate one. It documents rejections at two of those providers
in August 2026 and adds that both providers' load balancers already
negotiate hybrid ML-KEM key exchange, "so the gap is specific to
authentication" {{PAPER-S49}}.

A product meant for a 2030 deployment would need to enter FIPS 140-3
validation around 2028, given participants' estimate of about two years
on average from laboratory work to a CMVP certificate.

For stateful hash-based signatures, participants said SP 800-208 barred
state reuse and private-key export or cloning, complicating HSM backup
and clustering. Some wanted smaller SLH-DSA parameter sets because this
stateless scheme avoids the state problem. Because PKCS#11 lagged behind
new algorithms, integrators had to build against separate vendor
interfaces. Between vendors, participants said, key wrapping protects
the bits of a key and not its attributes, so a signing key can arrive as
an encryption key. Participants said PKCS#11 was designed for a host
talking to a smart card, not networked HSM clusters facing a strong
adversary. Their proposals for key transfer included attestation and
attribute binding.

Participants expected software-signing ecosystems to need years to move
and some operational-technology roots to be used to verify firmware
about 20 to 30 years after installation. They said post-quantum trust
anchors should reach verifiers early, because a trust anchor delivered
to such a device later, under a classical signature, can be forged, and
that one forged root unlocks a fleet. Crypto4A's paper identifies
offline verification needs when devices cannot reach certificate-status
or trust services {{PAPER-S11}}, and Siemens's slides describe isolated
networks and state a requirement for hash-then-sign modes for post-quantum signature algorithms {{SIEMENS-SLIDES}}.

Retiring classical roots risks leaving older verifiers unable to verify,
while keeping them preserves a downgrade path for an attacker able to
forge classical signatures, and participants left the retirement policy
unresolved, with no fast channel yet for changing verification policy.
Facti's paper warns that "generating a PQ signature should not be
confused with deploying post-quantum authentication" {{PAPER-S08}}, and
its slides leave open whether both signatures must validate, whether one
suffices, and what happens without post-quantum support
{{FACTI-SLIDES}}.

Asked what moves an organization that acts only on a regulatory
deadline, participants pointed to post-quantum requirements in
procurement and refresh contracts, because vendors respond to contract
dates. In the same exchange, participants said that logging firmware
signatures in a transparency log would at least detect a compromised
root key, though constrained devices might not be able to afford it.

- Facti's prototype added 0.56 seconds per build in the one
  configuration its paper evaluated {{PAPER-S08}}. npm would like to
  offer post-quantum signatures by 2030 and would probably wait at least
  12 months for people to adopt a client that verifies post-quantum
  signatures {{PAPER-S15}}. In discussion, participants estimated about
  two years on average for FIPS 140-3 validation.
- Participants described roots expected to verify firmware for about 20
  to 30 years, and left open the policy for ending acceptance of
  classical signatures.
- Participants reported that HSM integration required separate vendor
  interfaces, and that export and cloning rules for stateful keys
  constrained backup and clustering.
- Facti's slides leave open whether both build signatures must validate
  and what happens when a verifier lacks post-quantum support
  {{FACTI-SLIDES}}.

## Network Layer and DNS {#area-network}

Participants reported that the DNSOP working group had held its first
interim meeting on post-quantum DNSSEC the week before the workshop.
With resolver behavior still unmeasured, Verisign planned an MTL-signed
test server and sought resolver operators for measurement and
interoperability. A participant noted SIDN Labs' post-quantum signature
testbed on .nl. The Verisign presenters reported that MTL signing took
about a quarter as long as plain ML-DSA signing.

Burt Kaliski offered for Verisign, whose MTL design is among the
constructions, to write a survey of Merkle-tree designs. He said the
survey had been proposed at the PLANTS BoF a year earlier, and its venue
remained open.

A Cisco paper proposes aggregating signatures in the Resource Public Key
Infrastructure (RPKI) under one ML-DSA-65-signed Merkle root, with
signing time flat at 9 to 12 milliseconds from one certificate up to
about a million {{PAPER-S29}}. A participant pointed out that no
authority could sign the entire RPKI, so batching would happen within
each CA, over the objects its manifest lists.

Cisco's paper models one mutual SD-WAN control-connection handshake over
DTLS at 4 datagrams with RSA-2048 and 36 with ML-DSA-87 {{PAPER-S31}}.
In a separate simulation in Cisco's slides, at 3% loss with ML-DSA-87,
16.3% of DTLS 1.2 handshakes exceeded 5 seconds, against 0.2% with DTLS
1.3, and the 95th-percentile time to establish a connection was 15.1
seconds against 2.1 seconds {{CISCO-SDWAN-SLIDES}}. ML-DSA verifies in
well under a millisecond, the paper says {{PAPER-S31}}, and it
concludes, "The wire and the loss are the problem."

The NSA mandates
ML-DSA-87 for United States national security systems in its Commercial
National Security Algorithm Suite 2.0 (CNSA 2.0) {{CNSA-FAQ}}. The
presenters said ML-DSA-87 was used for testing and that its use was not
a product decision. They considered DTLS 1.3 the shortest migration path
because current releases supported it, and proposed pre-staging
certificates on the SD-WAN manager to keep chains out of the live
handshake.

One participant asked whether retransmission timers were driving the
handshake times under loss and suggested tuning them when the link's
characteristics were known, adding later that published comparisons of
virtual private network (VPN) protocols had mostly measured their
default timer settings. The Cisco presenters said the initial timer was
about one second and that they would look at tuning. Another participant
described tuning as difficult on long-delay SD-WAN links, agreed with a
participant who advised moving to DTLS 1.3 first, and said timeout
questions remained in every protocol, including TCP.

After a move to DTLS 1.3, the routers would still hold the classical
certificates built into them at the factory. Cisco's paper says those
certificates cannot be replaced and the routers holding them will be in
service for 7 to 10 years {{PAPER-S31}}. The presenters said classical
and post-quantum identities might coexist until about 2035 because a
complete hardware refresh by 2030 was impossible. The paper says that if
attackers can forge a controller identity, "they are handed the fabric"
(the whole SD-WAN network) {{PAPER-S31}}.

A participant asked how
downgrade is prevented, and said that after a cryptographically relevant
quantum computer exists an attacker can forge a classical certificate
and spoof a controller, a downgrade path that remains until every node
and controller has migrated to ML-DSA. The presenters agreed that the
attack would become possible once such a computer existed while
classical identities were still accepted. Participants did not resolve
how to handle the period in which classical and post-quantum identities
would coexist, or who would be responsible for shared definitions of
post-quantum readiness.

- The Verisign presenters reported that MTL signing took about a quarter
  as long as plain ML-DSA. Verisign planned a test server and sought
  resolver operators to measure resolver behavior and interoperability.
- A participant asked whether batching delays a DNS answer, and was told
  that MTL batching happens during provisioning, over zone updates.
- In the simulation in Cisco's slides, at 3% loss with ML-DSA-87, 16.3%
  of DTLS 1.2 handshakes took more than 5 seconds, against 0.2% with
  DTLS 1.3 {{CISCO-SDWAN-SLIDES}}, and the presenters proposed moving to
  DTLS 1.3 before changing credentials. One participant said in the
  session, "Please don't do DTLS 1.2 and PQ."
- Pre-staging certificate chains could reduce handshake traffic
  {{PAPER-S31}}. The Cisco presenters agreed in discussion that while
  classical factory identities remain accepted, an attacker who can
  forge one could impersonate a controller and take over the network.

## Merkle Tree Certificates {#area-mtc}

A language model given the MTC draft and the log specifications produces
a compliant implementation in a few hours, Aaron Gable said, if one
accepts the output. He said Let's Encrypt's four-person team had spent
about five months on a high-assurance implementation, integrated with
its CA and almost done. No library yet assembled the MTC signature
block. Few HSMs supported ML-DSA, and fewer carried the FIPS approval
that private-PKI audits may require.

The log needed a single writer holding a tight lock, Gable explained,
because concurrent writers could sign conflicting root hashes. TrustAsia's Zoey Wang
sought mirror synchronization guidance, and Gable reported missing
monitoring tools for private MTC deployments.

Enrollment protocols usually assume one request produces one
certificate, but a second, smaller certificate can be produced hours
later using a landmark. A panelist knew of no enrollment protocol that
handled that sequence: ACME can tell a client to try later but does not
handle more than one certificate. The panelist added that batching may
make issuance take about 1.2 seconds instead of 0.4, which breaks
one-second timeouts.

When a participant said SCEP remained a common
enterprise enrollment path, the reply was that SCEP cannot move to post-quantum algorithms because its encryption assumes RSA keys.

David
Benjamin described delivery of more than one certificate
through CA enrollment, ACME clients, configuration layers, serving software, and TLS
libraries, a pipeline he called under-invested.

The panel clarified that the log holds the full to-be-signed certificate
data with each public key replaced by its hash, so a hash identifies an unrecognized key but a check for weak keys needs the full key. Gable later said a private MTC CA should
probably keep full public keys for at least the lifetime of the system.

To deliver the landmarks needed for smaller certificates, a panelist
favored an operating system (OS) service, while a participant argued
that applications could fetch the landmarks themselves. Deployments
seeking transparency or reduced HSM work would mostly use standalone
certificates, another panelist expected. Viktor Dukhovni distinguished
browsers that reuse landmarks from applications that open one connection
and need neither transparency nor the landmark optimization.

Gable said landmarks are easier with client authentication, where
relying parties are few and controlled, than with browsers in the Web
PKI: a factory could sign about 100,000 device certificates in one tree,
declare a landmark, and give it to the relying party. In the enterprise
session a participant said a device on an assembly line may get only
about 20 milliseconds of connectivity to make a key and obtain a
certificate, so manufacturing could be the best case for batched
issuance or the worst. In the same session, Tirumaleswar Reddy.K of
Nokia said MTCs for client certificates were not useful for reaching
internal enterprise services and were mostly for EAP, where mutual
authentication means that landmark certificates on both sides shrink the
handshake and cut round trips.

Wang said work on audit criteria had started. Gable said security
requirements largely carry over, while interoperability requirements
such as object identifiers, encodings, and extensions need changes:
WebTrust lists four allowed algorithms, none of them post-quantum.

- Gable explained that an MTC log needs a single writer so that restarts
  and replicas do not sign conflicting root hashes.
- A panelist expected deployments seeking transparency or reduced HSM
  work to use mostly standalone certificates without depending on
  landmark delivery.
- A panelist knew of no enrollment protocol that handled one request
  yielding a standalone certificate and a later, smaller
  landmark-relative certificate.
- Dukhovni noted that landmarks help where a relying party such as a
  browser reuses them across connections, adding that MTC is unnecessary
  when neither landmark optimization nor transparency is needed.

## Web TLS {#area-web}

Chrome's paper describes plans for a post-quantum iteration of the
Chrome Root Store built on MTCs, with an initial bootstrapping targeted
for the first quarter of 2027. It names dropping classical CAs from
clients as the transition target, with dropping classical TLS keys "a
far future milestone." Chrome shipped ML-DSA support for private PKI
roots and TLS keys in June 2026, and the Chrome Root Store change does
not apply to private PKIs and user-added roots {{PAPER-S46}}.

David Benjamin's slides gave a timeline, labeled optimistic, in which
the Chrome Root Store removes all CAs that do not issue MTCs in the
second half of 2028 {{CHROMIUM-SLIDES}}.

Benjamin proposed an opt-out certificate through which a post-quantum CA
would certify a server's existing classical key, allowing clients to
stop trusting classical CAs while those servers retained their existing
authentication weakness.

Mozilla's Dennis Jackson presented an early-stage proposal for TLS that
would allow zero round-trip (0-RTT) connections on a client's very first contact with a server. This preflight proposal uses a
DNS-published short-lived KEM public key and its MTC to authenticate the
server implicitly through KEM decapsulation, omitting Certificate and
CertificateVerify messages and allowing early data without making DNS an
authentication dependency {{PAPER-S47}}.

Jackson said Benjamin's CA-based migration plan protects a site only
once every client removes classical CAs, and costs servers about 5 KB
more per chain, which makes it hard to sell at the start. Benjamin
estimated that Certificate Transparency logs would grow about tenfold
with conventional ML-DSA certificates and shrink to about one tenth of
their current size with MTCs. Preflight's early-data forward secrecy is
limited by the seven-day lifetime of its DNS-published key, while the
rest of the connection keeps forward secrecy as today.

When one participant asked why the opt-out state could not be final for
a low-value site whose threat model has no active attacker, another
replied that the choice is not the server operator's alone, because
users may want their traffic protected whatever the operator thinks. A
participant added that an HTTPS URL means the same thing whether a
low-value site or a bank is behind it, so a client can have only one
HTTPS policy for both.

Jackson favored PQ-HSTS, a server-declared commitment to post-quantum
authentication patterned after HTTP Strict Transport Security, so that
an operator could finish its own transition without waiting for
browsers. Benjamin replied that deploying PQ-HSTS starts a time bomb
unless the removal of classical CAs from clients is already under way.
He wanted it only as a separate opt-in on top of a post-quantum
certificate, because a browser that automatically remembered every
server it saw with a post-quantum certificate would prevent those
servers from safely rolling back, and Chrome's paper calls PQ-HSTS at
most a temporary stopgap {{PAPER-S46}}.

For state services still reached through TLS 1.0 and 1.1 clients, which
{{RFC8996}} deprecates, one participant proposed bundling the
post-quantum requirement with the upgrade to TLS 1.2 or 1.3 to get it
funded. Another participant challenged cutting off the citizens who use
those clients, and called the burden of removing Internet-based services
for people not wealthy enough to afford up-to-date devices and forcing them
to use phone-in or in-person service "a time tax."

- Benjamin's paper argues that a client is protected only when it stops
  accepting classical CAs, whatever servers have deployed {{PAPER-S46}}.
  In his proposal, opt-out certificates let clients stop trusting
  classical CAs before legacy servers upgrade, while leaving those
  legacy servers with their existing authentication weakness.
- A participant said that when a preflight DNS record is missing, the
  client loses the early-data optimization, Encrypted Client Hello
  (ECH), and Application-Layer Protocol Negotiation (ALPN) hints.
  Jackson said DNS was an optimization, not a dependency.
- Issuing a seven-day credential from a CA, a participant warned, puts
  domain validation and the CA into weekly renewals, where a failure
  over a three-day weekend risks an outage.
- A participant asked what state services should do for citizens whose
  devices still use TLS 1.0 and 1.1. The answers ranged from cutting
  those clients off to funding their upgrade through the post-quantum
  mandate.

## Enterprise PKI and Root Migration {#area-enterprise}

Chainguard's paper reports a private ML-DSA-87 CA in operation,
with the company's services behind it upgraded to support ML-DSA {{PAPER-S49}}.
However, no participant in the enterprise session reported a post-quantum
enterprise PKI in production.

John Gray said Entrust had
supported classical root rollover for about 20 years, using the
old-with-new and new-with-old link certificates of the Certificate
Management Protocol {{RFC4210}} (since obsoleted by {{RFC9810}}), but
participants expected parallel classical and post-quantum hierarchies
for years, because clients updated unevenly and did not all implement
rollover. One participant said of a classical root that signs a
post-quantum one, "The thing that you're rooting is the thing that's
about to die."

Where TLS stacks lacked ML-DSA, Entrust carried
post-quantum client authentication inside classical TLS, and Gray said
that with the workaround one identity held both ML-DSA and RSA keys and
some users had about three key pairs.

A paper by Panos Kampanakis and Viktor Dukhovni reports tests of
cross-signed chains in OpenSSL, s2n-tls, and nginx (using OpenSSL). Each
server chose a chain by the public key of the leaf certificate and did
not honor the signature algorithms the client advertised for the
certificates above it, so a client that advertised only ECDSA could be
sent a post-quantum intermediate and fail to authenticate {{PAPER-S23}}.

A paper by Tirumaleswar Reddy.K of Nokia and Hannes Tschofenig of the
University of the Bundeswehr Munich describes two "migration gates" in
enterprise and mobile networks that no protocol change removes
{{PAPER-S44}}. The first is set at manufacture: a device made today with
a classical credential relies on that credential whenever it bootstraps,
unless the credential can later be replaced, so for equipment with a
service life of ten or fifteen years decisions made on the production
line today can determine which devices can take part in a later
migration. The second is the trust anchor. The operator and the device
each have to trust the other side's post-quantum CA: enrollment fails
when one side presents a certificate chain the other does not yet
recognize, and some constrained devices cannot update their trust anchor
at all.

The paper adds that a larger chain can make an IKEv2 or EAP exchange
fail outright: when one fragment is lost, IKEv2 retransmits the whole
fragmented message after the retransmission timer expires, and existing
EAP implementations limit how much certificate data they can carry
{{PAPER-S44}}.

The paper also says that ML-DSA signing needs substantially more working
memory than verification: "Firmware can add an algorithm, but it cannot
add the memory or processing power the hardware does not have." It says
that a network operator cannot disable the classical authentication path
until every device that still depends on it has been upgraded,
reconfigured, or retired {{PAPER-S44}}.

Netflix's paper states that moving its protocols to post-quantum
authentication "is not a substitution problem" and describes reducing
the number of required signatures. Where non-repudiation is unnecessary
and the threat model permits, Netflix prefers authentication based on
key derivation with HMAC or authenticated encryption with associated
data (AEAD), trading one set of guarantees for another {{PAPER-S17}}.

Ian McDiarmid-Sterling of Netflix said signing everything had let
Netflix treat device types uniformly, and that the costs of post-quantum
signatures and of HSMs changed whether that uniformity was worth it.
McDiarmid-Sterling said that in giving up that uniformity Netflix took
on complexity and had to handle devices according to their guarantees.
Asked by Dukhovni whether the approach reinvented Kerberos,
McDiarmid-Sterling said the protocol loosely resembled TLS with
pre-shared keys (TLS-PSK) and Kerberos, and that owning both client and
server avoided the issues discussed that day.

Many identity systems used signatures because they were easy, one
participant said, arguing that where third-party validation was
unnecessary, HMAC and the identity provider's introspection API might
fit better than ML-DSA or composites. Another participant asked whether
a server that both issues and validates a JSON Web Token (JWT) should
use HMAC or AEAD instead of ML-DSA, noting that two microservices would
need the symmetric secret where only one would need a signing key.

A participant replied that a service that needs to read a token's claims
may not be trusted with the key that checks them. A participant recalled
a symmetric OAuth design that had Amazon's support before post-quantum
cryptography and was dropped because public key was simpler, and said
LoRaWAN- and Sigfox-class radios might need symmetric cryptography.
Another participant raised the difficulty of provisioning pre-shared
keys, and another reported that at least one country's migration
regulation rejected a switch to symmetric-only authentication.

Two vendors had already shipped firmware signing that combines a
classical signature with LMS. The roots in one vendor's personal
computers and printers cannot change, and some of the other's customers
do not allow the field updates needed to retire the classical
signatures. A speaker for that second vendor said LMS is the backup if a
cryptographically relevant quantum computer appears. One participant
said that in such a hybrid, mishandling an LMS key, for example by
reusing a leaf, is less of an emergency than with LMS alone: "You don't
need to panic this morning. You can panic next week."

Drawing on conversations with banks, a participant asked about
conventional ML-DSA certificates in the browser root store alongside MTCs. David Benjamin asked which serving infrastructure would break, and the participant planned to return with specifics on which infrastructure the banks meant. Another participant noted that a bank running its own
PKI installs its own anchor and expects no Certificate Transparency, so
the question splits into whether validation software will accept the
bank's own certificates and what the bank can buy. The question bears on
the private-PKI gaps also noted in {{area-mtc}}.

John Mattsson estimated that a mutually authenticated ML-DSA and ML-KEM
exchange on a constrained radio requires a minimum of about 6,400 bytes, without stating parameter sets. With KEM-based authentication and
FN-DSA, his estimate was about 3,000 bytes, still too much for networks
that may transmit only a few hundred bytes per hour.

Participants reported web application firewalls rejecting new values in
TLS's signature_algorithms_cert extension, through filters written after
a TLS stack crashed on an unknown signature algorithm. They suggested
sending GREASE values {{RFC8701}} in that extension, which they said the
original GREASE rollout had not covered. Participants saw no sense in
adding post-quantum authentication to TLS 1.0, because upgrading TLS 1.0
clients to TLS 1.3 first would be less work.

One participant argued that hybrids gave operators time to respond to
severe implementation bugs, while another considered mistaken trust
decisions likelier than algorithm failures and argued that hybrids would
not fix them unless two CAs attest to the same thing. Mattsson said that
Ericsson had been offered two vendors' implementations that used
separate signatures but did not verify both components, and that
Ericsson did not plan to use current composite constructions, whose
regulatory acceptance he called uncertain. Participants left unresolved
whether deprecating one component deprecated the composite under the
European Union's Agreed Cryptographic Mechanisms (ACM) text, and sought
a decision guide that distinguished subject changes, issuer changes, and
different issuing CAs.

- Gray said that about 20 years after Entrust introduced
  link-certificate rollover, some clients still did not implement it.
  His alternative was a parallel PKI and an operation to move users to
  it.
- Where TLS stacks lacked ML-DSA support, Entrust used application-layer
  authentication, Gray said, and some users managed about three key
  pairs.
- Even with KEM-based authentication and FN-DSA, Mattsson estimated a
  mutually authenticated exchange at about 3,000 bytes, which was still
  too large for radios that send only a few hundred bytes per hour.
- Participants disputed whether composites give operators time to
  recover from implementation bugs or fail to protect against a bad CA
  trust decision, and left open whether deprecating one component
  invalidates the composite under regulation.

# Conclusions {#conclusions}

The authors selected the statements below from the workshop record and
arranged them in four lists, each statement ending with the section that
carries its evidence. None was put to a vote, and none is a consensus or
an IAB position.

## General Statements {#c-general}

1. Participants and papers reported deployment obstacles in the systems
   around the algorithms: FIPS 140-3 validation delays, bans on
   exporting or cloning stateful private keys, PKCS#11 without
   post-quantum support, incompatible private-key formats, handshakes
   that exceeded TCP's initial congestion window, too little device
   memory for certificate verification, and package clients needing
   upgrades before signers can switch ({{stops}}, {{roots}}).
2. Participants argued that verifiers and the roots they trust take
   longest to change and have to change first. npm's paper says the
   registry would probably wait at least 12 months for people to adopt a
   client that can verify post-quantum signatures before it offers them
   {{PAPER-S15}}. Participants described firmware roots with lifetimes
   of about 20 to 30 years ({{roots}}).
3. Participants warned that a new root protects a deployment only when
   verifiers stop accepting the old one. Benjamin argued that a client
   is protected only when it stops accepting classical roots and that it
   cannot require post-quantum certificates until almost all of its peer
   services serve one {{PAPER-S46}}. Participants wanted a fast channel
   to change verification policy but left its mechanism unresolved
   ({{roots}}, {{area-code}}).
4. Participants reported that an algorithm's speed on a processor did
   not predict what it would cost inside an application, and asked for
   whole-operation benchmarks that distinguished reused keys from
   single-use keys ({{stops}}, {{area-embedded}}).
5. For devices that could not upgrade, participants proposed segmenting
   them and treating their traffic as cleartext, with upgraded segments
   protected against downgrade ({{roots}}).
6. Participants suggested framing guidance as what a system that wants
   to transition should know, as with the move from SHA-1 to SHA-2,
   rather than as a mandated date ({{area-embedded}}, {{follow-on}}).

## Specific Statements about Techniques {#c-techniques}

1. The Cisco SD-WAN presenters considered DTLS 1.3 the shortest
   migration path because current releases supported it, and their
   simulation showed 16.3% of ML-DSA-87 handshakes taking over five
   seconds with DTLS 1.2 at 3% packet loss, compared with 0.2% with DTLS
   1.3. A participant asked whether timers drove the result, and
   cautioned that performance comparisons of VPN protocols had mostly
   measured their default timer settings ({{stops}}, {{area-network}}).
2. A first flight of handshake messages larger than TCP's initial
   congestion window adds a round trip and exposes more data to loss.
   One participant listed packet limits in DNS, network-access
   authentication, low-power radios, and stateless first flights
   ({{stops}}, {{area-embedded}}).
3. The GDS paper names Pushed Authorization Requests as one way to stay
   within URL limits, with security and migration questions of its own
   ({{area-identity}}).
4. Participants put FIPS 140-3 validation at about two years on average
   from laboratory work to a CMVP certificate, so a product meant for a
   2030 deployment has to enter validation around 2028 ({{area-code}}).
5. Stateful signing rules complicated HSM backup and clustering. Some
   participants wanted smaller SLH-DSA parameter sets because this
   stateless scheme avoids the state problem ({{area-code}}).
6. Participants reported that when PKCS#11 did not yet support new
   algorithms, vendors shipped their own interfaces. The session chair
   asked whether participants should develop one PKCS#11 position before
   approaching OASIS. Participants proposed attestation with attribute
   binding for key transfer between vendors, where key wrapping protects
   the bits of a key and not its attributes, so a signing key can arrive
   as an encryption key ({{area-code}}, {{follow-on}}).
7. Participants favored the 32-byte seed as the stored and exchanged
   form of ML-DSA private keys, which {{RFC9881}} allows and recommends,
   and some considered the ML-DSA encoding choice too late to reopen
   ({{area-embedded}}).
8. Participants explained that landmark-relative Merkle Tree
   Certificates (MTCs), which are smaller than standalone MTCs, depend
   on relying parties receiving recent landmarks. Participants
   identified unfinished work on single-writer logs, mirrors, landmark
   distribution, enrollment for a second certificate, and monitoring
   ({{fit}}, {{area-mtc}}).
9. Dukhovni distinguished browsers that reuse landmarks from
   applications that open one connection and need neither transparency
   nor the landmark optimization, and Gable said a factory could share
   one landmark across its device certificates. Aleutian AI's paper
   rejects tree signing for records checked individually because each
   check would need an inclusion proof {{PAPER-S38}} ({{fit}},
   {{area-mtc}}, {{area-embedded}}).
10. KEM-based authentication may use fewer bytes than a signature in an
    online handshake, but it proves a party's identity only to the peer
    in that handshake, so it cannot authenticate firmware, packages, or
    archived documents that must be verified independently and offline.
    Participants sought coordination across TLS, IPsec, LAKE, and SSH
    ({{fit}}, {{follow-on}}).
11. Verifiers in different languages can disagree on the signed bytes.
    Aleutian AI's paper answers with version dispatch, lockstep verifier
    releases with shared test vectors, and a shadow period before
    producers switch encodings {{PAPER-S38}} ({{area-embedded}}).
12. A participant argued that where third-party validation was
    unnecessary, HMAC and the identity provider's introspection API
    might fit better than ML-DSA or composites. Participants raised the
    distribution and provisioning of shared secrets and regional
    migration rules as constraints ({{area-enterprise}}).

## Problem Statements and Concerns {#c-problems}

1. Participants reported that JOSE and OAuth changes and post-quantum
   conformance tests were prerequisites for identity-provider migration.
   They described eIDAS 2.0 and the European Digital Identity Wallet as
   still classical ({{area-identity}}).
2. Benjamin described the pipeline from CA through ACME clients and
   serving software to TLS libraries as under-invested for carrying more
   than one certificate ({{fit-mtc}}, {{area-mtc}}, {{area-web}}).
3. When a hash-based signature is added to identity cards, a legitimate
   older card and a forged one both lack it, and participants found no
   agreed way for a verifier to tell them apart ({{area-identity}}).
4. One vendor's hardware roots in personal computers and printers cannot
   change, and another vendor's customers do not allow the field updates
   needed to retire classical firmware signatures ({{roots}},
   {{area-enterprise}}).
5. Participants found no shared meaning of "PQC-ready" for HSMs. On Day
   2, one participant said a terminology draft could help, and another
   participant in the Day 2 wrap-up was not sure which organization, if
   any, the question belonged to ({{stops-validation}}).
6. Participants said AI coding agents re-implement cryptography where
   they should call a library. They wanted implementation guidance that
   coding agents could find and read, alongside review practices to
   catch ad hoc cryptography ({{stops}}, {{area-embedded}},
   {{follow-on}}).
7. Web application firewalls rejected new TLS signature_algorithms_cert
   values, participants reported, and they suggested GREASE {{RFC8701}}
   ({{area-enterprise}}).
8. Participants reported that jurisdiction rules differed. Day 2
   speakers disagreed over whether the European Union's Agreed
   Cryptographic Mechanisms (ACM) text is clear about a composite with a
   deprecated component ({{themes-diverging}}, {{area-identity}},
   {{area-enterprise}}).

## Open Disagreements {#c-open}

1. Whether a composite is worth its cost in a public PKI: the argument
   that a composite gives operators time to replace keys after a
   failure, against the view that a mistaken trust decision is likelier
   than an algorithm failure ({{fit}}, {{area-enterprise}}).
2. When an operator may claim post-quantum protection: once it declares
   a server policy, or only once clients remove classical trust, with
   opt-out certificates for servers that keep classical keys ({{roots}},
   {{area-web}}).
3. Whether the end state for issued credentials is purely post-quantum
   or hybrid indefinitely ({{area-identity}}).
4. Whether an operator under a post-quantum mandate should withdraw
   service from citizens on TLS 1.0 and 1.1 clients, which {{RFC8996}}
   deprecates, or fund their upgrades ({{area-web}}).
5. Whether a composite remains acceptable when one of its components is
   deprecated ({{area-enterprise}}).
6. Whether landmark delivery should use an OS service or applications
   fetching the landmarks themselves ({{area-mtc}}).
7. Whether the ML-DSA private-key encoding choice is too late to reopen
   ({{area-embedded}}).

# Follow-On Work {#follow-on}

An owner is named for a follow-on item only where a participant offered
to do it, and none was recorded for the other items. A venue is named
only where participants suggested one.

On 27 October 2026, the chairs opened an attendee poll asking which of
five follow-ups each participant would work on. The five were deployment
guidance, long-lived devices and roots of trust, KEM-based
authentication, Merkle-tree designs, and PKCS#11 and HSM interfaces. The
chairs left venues to be settled afterwards and said not all of the work
belonged at the IETF, as a participant said of PKCS#11. Participants
sought coordination of KEM-based authentication across TLS, IPsec, LAKE,
and SSH.

In August 2026, Carr Digital LLC published three datasets. The first
measures the certificate chains served by real websites against what a
server can send in its first flight {{CARR-BUDGET}}. The second covers
how clients validate post-quantum and hybrid chains {{CARR-MATRIX}}, and
the third what TLS server stacks send when they hold no chain the client
accepts {{CARR-SELECTION}}. Their author, Danny Carr, was one of the
workshop's note-takers, and the workshop did not review the datasets.

Kaliski offered for Verisign to write a survey of Merkle-tree designs,
and a group of volunteers formed after the workshop. The survey would
cover MTCs, MTLs, nested trees, and CT-style constructions, with
requirements for a reusable primitive. It would be offered as input to
the relevant working and research groups, and its venue remained open.
Verisign also planned an MTL-signed test server and sought resolver
operators for measurements and interoperability. Beyond the survey,
participants proposed Merkle-tree interoperability work at an IETF
Hackathon and asked whether they could help move post-quantum DNSSEC
(PQ-DNSSEC) forward in the IETF, where DNSOP had held a first interim
meeting on it.

Participants proposed a hybrid decision guide for identity cards, legal
signatures, firmware, hardware roots, and Web PKI agility to explain the
problem each design addressed. It would compare the layer of
combination, separability (how tightly the parts of a hybrid are bound),
and CA identity (the post-quantum certificate may come from a different
CA) and ask whether deployments could converge on fewer options.

The session chair asked whether participants should develop one PKCS#11
position before approaching OASIS, and the notes record no answer.

Participants noted the lack of a mechanism to retire classical trust after
installing a post-quantum root. They proposed a fast channel to
distribute verification policy and make post-quantum verification
authoritative after a period with classical and post-quantum signatures
in parallel, and left its mechanism open.

Participants said that MTC still required operational experience and better tooling,
particularly around scaling single-writer logs,
suitable HSMs, mirror synchronization, landmark distribution, enrollment
that returned certificates at different times, and private-PKI
monitoring tools.

Participants proposed segmenting devices that could not upgrade and treating their traffic as cleartext. They
also proposed guidance that coding agents could find and read, alongside
review practices to catch ad hoc cryptography, and suggested PQUIP as a
venue.

Reflecting on the workshop discussion, one participant said, "We don't
have to have that single standard that would cover everything."

Adding post-quantum authentication to TLS 1.0 made no sense,
participants in the enterprise session said ({{area-enterprise}}), and a
participant advised against using DTLS 1.2 with post-quantum credentials
({{area-network}}). Participants suggested framing guidance as what a
system that wants to transition should know, rather than as a mandated
date ({{area-embedded}}, {{conclusions}}).

# Security Considerations

This report introduces no protocol and records security arguments
without resolving the choices that participants disputed. Participants
described downgrade paths available to an attacker able to forge
classical signatures until verifiers stop accepting classical
credentials alongside post-quantum credentials. The enterprise session
examined whether hybrids give deployments useful recovery time after
implementation failures, and how their costs depend on replacement
schedules.

The MTC discussion identified the risk of a log signing conflicting tree
heads after concurrent writers or automatic restarts. The body describes
three other risks. The private key of a stateful hash-based signature
scheme carries signing state that must never be reused ({{terminology}},
{{area-code}}). KEM-based authentication is repudiable, so a transcript
is no evidence to a third party that the peer took part
({{terminology}}). One archive deployment kept its ML-DSA signing keys
at a cloud key service's software protection level, without hardware
protection {{PAPER-S38}} ({{area-embedded}}).

The body of this report describes several failure modes and changes in
protection. With an opt-out certificate, a server that keeps its
classical key remains exposed to an attacker able to forge classical
signatures ({{area-web}}). Entrust implemented post-quantum client
authentication in the application layer inside classical TLS
({{area-enterprise}}). Netflix moved device protocols that do not need
non-repudiation from signatures to a shared-secret HMAC, which gives up
public verifiability ({{area-enterprise}}). Participants proposed
treating traffic from unupgradable devices as cleartext ({{roots}}).
When a hash-based signature is added to identity cards, a forged card
and a legitimate older one both lack it ({{area-identity}}). Two
implementations with separate signatures did not verify both component
signatures ({{area-enterprise}}).

Every figure and estimate in this report is as a participant or a paper
reported it. The workshop did not verify them, and it did not assess the
security of ML-DSA, SLH-DSA, or any combiner.

# IANA Considerations

This document has no IANA actions.

--- back

# Workshop Agenda

Times are Prague local time, Central European Summer Time (CEST).

## Sunday, 11 October: Czech Technical University

Day 1 was in person only and operated under the Chatham House Rule.

### 09:30 National ID and Digital Identity

- UK GDS: "Post-quantum authentication for digital identity services in
  the cloud" {{PAPER-S22}}.
- D-Trust: "Position Paper - Accelerating the Deployment of Post-Quantum
  Authentication" {{PAPER-S36}}.

10:50 Break.

### 11:20 Performance and Embedded Systems

- PQShield: "Making Post-Quantum Authentication Fit in Embedded Stacks"
  {{PAPER-S51}}.
- Zscaler: "Beyond Algorithm Choice: Initial Lessons from Preparing a
  Large Cloud Proxy Service for Post-Quantum Authentication"
  {{PAPER-S21}}.
- Aleutian AI: "Per-record ML-DSA-65 in a synchronous write path"
  {{PAPER-S38}}.

13:20 Lunch.

### 14:20 Code Signing, Keys, and Hardware

- GitHub/npm: "Package Signing with Post-Quantum Cryptography"
  {{PAPER-S15}}.
- Siemens: "Challenges in adopting post-quantum" {{SIEMENS-SLIDES}}.
- Facti: "From Signature Generation to Operational Verification:
  Deployment Lessons from Hybrid Post-Quantum Software Signing in CI/CD"
  {{PAPER-S08}}.
- Crypto4A: "PQWS Workshop Submission - Keys, Hardware, and
  Software/Firmware Signing" {{PAPER-S11}}.
- Chainguard: "ML-DSA Certificate issuance and the managed-cloud gap"
  {{PAPER-S49}}.

16:30 Day 1 wrap-up.

## Monday, 12 October: Cisco Prague

Day 2 was on the record, with remote participation offered.

### 09:00 Network Layer and DNS

Chair: Yaroslav Rosomakho.

- Verisign: "How Merkle Trees Can Help Address Post-Quantum DNSSEC (and
  Other) Challenges" {{PAPER-S18}}.
- Cisco: "Post-Quantum Login and Authentication Problems in SD-WAN"
  {{PAPER-S31}}.
- Cisco: "Post-Quantum Authentication for BGPsec/RPKI, SRv6, and Agentic
  AI NetOps in Carrier Networks" {{PAPER-S29}}.
- Adva: "PQ Authentication in Optical Transport Networks: Deployment
  Experience and Open Questions" {{PAPER-S25}}.

### 11:30 MTC/PLANTS Roundtable

Chair: Mike Ounsworth.

The panel used prepared questions without talks. Panelists were Aaron
Gable (ISRG/Let's Encrypt), Mike Kushner (Keyfactor), David Benjamin
(Google/Chrome), and Zoey Wang (TrustAsia, remote). Related papers were
{{PAPER-S32}} and {{PAPER-S26}}.

### 13:40 Web TLS

Chair: Nick Sullivan, with Yaroslav Rosomakho.

- Google/Chrome: "Post-Quantum Authentication for the Web"
  {{PAPER-S46}}.
- Mozilla: "TLS Preflight: smaller, faster and more private handshakes"
  {{PAPER-S47}}.

### 15:30 Enterprise Deployment and Root Migration

Chair: Vladimir Soukharev.

- Netflix: "Post Quantum Authentication at Netflix" {{PAPER-S17}}.
- Nokia/UniBw: "Post-Quantum Authentication in Enterprise and Mobile
  Networks" {{PAPER-S44}}.
- Entrust: "Post-Quantum Authentication: Preparing Digital Identity for
  the Quantum Era" {{PAPER-S27}}.
- AWS/OpenSSL: "Cross-signed Cert Transition Challenges" {{PAPER-S23}}.
- Ericsson: "Lessons from a Decade of Post-Quantum Authentication"
  {{PAPER-S45}}.

### 17:50 Day 2 Wrap-Up and Next Steps for the Report

Nick Sullivan led the closing discussion.

# Workshop Attendees

To be completed in a later revision.

# Program Committee {#pc}

- Hoss Shafagh
- Mike Ounsworth
- Murugiah Souppaya
- Nick Sullivan
- Suresh Krishnan
- Thom Wiggers
- Tim Hollebeek
- Vladimir Soukharev
- Yaroslav Rosomakho

# IAB Members at the Time of Approval
{:numbered="false"}

<!-- RFC Editor: the IAB supplies this list at approval. -->

To be completed at approval.

# Acknowledgments
{:numbered="false"}

The authors thank the Program Committee for assembling the program, and
the Czech Technical University and Cisco for hosting the workshop, and
the note-takers, including Danny Carr, whose notes are part of the
record of the second day.
