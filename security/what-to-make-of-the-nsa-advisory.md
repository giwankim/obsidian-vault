---
title: "What to Make of the NSA Advisory"
source: "https://words.filippo.io/nsa-advisory/"
author:
published: 2026-12-03
created: 2026-12-04
description: "Reading between the lines of today's NSA advisory, that implies 256-bit elliptic curves are likely broken or significantly weaker than we thought."
tags:
  - "clippings"
---

> [!summary]
> Filippo Valsorda reads between the lines of a December 2026 NSA advisory urging an immediate transition to post-quantum cryptography. He infers that a classical attack disclosed by AI labs has broken or seriously weakened 256-bit elliptic curves (P-256, Curve25519/X25519/Ed25519), while RSA and P-384 may hold as stopgaps and ML-KEM/ML-DSA are unaffected. His advice: move key exchange to ML-KEM hybrids such as X25519MLKEM768 now, shift authentication to ML-DSA (or RSA 3072/P-384 where that isn't possible), and plan contingencies in case attacks improve.

The NSA has just published [an advisory recommending an “immediate transition to post-quantum cryptography.”](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)

Frustratingly, the implications are somewhat hard to interpret, especially without background on what the NSA’s standing recommendations are.

In this (hastily drafted, sorry) post I will try to help decipher them, because the message is pretty clear reading between the lines, and it is important and urgent. The audience is mostly other cryptography engineers or security practitioners. For everyone else: as usual, make sure you can update things.

The summary is:

1. 256-bit elliptic curves (P-256 and Curve25519/X25519/Ed25519) are likely broken or significantly weaker than we thought;
2. RSA and P-384 *might* be fine as an interim solution, but attacks only get better and quantum computers are still coming, so they can only be a stopgap;
3. ML-DSA and ML-KEM are doing fine and it’s what we need to move to ASAP, much quicker than we had planned.

Below, I will quote from the [NSA press release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), the [ONCD, NSA, and CISA joint statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/), and the [NSA advisory](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF).

> NSA advises National Security Systems (NSS) owners, operators, and vendors to immediately accelerate the transition to post-quantum cryptography (PQC).
>
> Organizations must prioritize the transition to PQC before outdated systems can be exploited.

This is the top-level bit: move to PQC, now, much faster than you planned.

When the NSA says PQC, they mean ML-DSA and ML-KEM. Their CNSA 2.0 guidelines allow only ML-KEM and ML-DSA as general-purpose algorithms.

CNSA 2.0 specifically requires the largest parameters, ML-DSA-87 and ML-KEM-1024, but that’s because it uniformly targets the 256-bit security level. I notice that their top-level message is “PQC,” not “CNSA 2.0.” In fact, they relegate

> When noting PQC throughout, CNSA 2.0 is the guidance specific for NSS.

to a footnote. I take this to suggest there is no new concern about either ML-DSA or ML-KEM.

(It is unfortunate that just yesterday we got a result about lattices, but that result [is completely theoretical](https://bsky.app/profile/susurrusus.bsky.social/post/3n3mscq4nck2q) and should not have gotten as much attention as it did. If anything, it should give us confidence that the labs *are* looking at ML-DSA and ML-KEM, and this is the best they found.)

> Adversaries are already collecting encrypted information to decrypt once the capabilities become available.

This is a good warning about harvest-now-decrypt-later. Your priority should be getting to PQ confidentiality, but PQ auth also went from a later thing to a now thing.

Again, you should *already* be on post-quantum key exchange (ML-KEM) everywhere, but if you aren’t, start there. Non-PQ connections (by and large secured by P-256 and X25519) might be retroactively compromised much sooner than anticipated.

> Frontier SI companies have engaged with the U.S. government to responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use. This threat, alongside the existing concerns about quantum computing, presents a significant threat to cryptographic systems protecting sensitive information.

The news is specifically something disclosed by AI companies. This, to me, says this is a classical attack, because no quantum algorithm would “present a significant threat to cryptographic systems” without *also* a big progress in CRQC development, which is not mentioned anywhere.

> Record which algorithms each system uses for key establishment, signatures, and certificates, particularly checking for algorithms not approved in CNSA 2.0 or CNSA 1.0 (e.g., DSA, elliptic curves other than P-384 or P-521 for ECDH or ECDSA, EdDSA, deprecated Diffie-Hellman groups, pairing-based cryptography).

This is the most telling bit. It’s a list of bad things you need to inventory across key exchange and authentication.

**They are *explicitly* calling out the P-256 elliptic curve (by exclusion), and Ed25519 (which is the only EdDSA in the NIST specifications).** This implicates X25519/Curve25519/Ed25519 along with P-256.

**They are *not* calling out RSA.**

“DSA” and “deprecated Diffie-Hellman groups” mean finite field DSA and DH, which you already should not be doing and that are essentially gone from the TLS, WebPKI, and SSH ecosystems.

“Pairing-based cryptography” is preponderantly done over curves with ~256-bit prime subgroup order, so it’s another hint we lost 256-bit ECC specifically. (Don’t be confused by BLS12-381’s name, its group order is 255 bits.)

> If needing a hybrid key exchange, configure according to IETF RFC 10024 specifications.

The NSA wants you to move to PQC *in such a rush* that it’s saying explicitly, against all its previous recommendations, that you can use the X25519MLKEM768 hybrid key exchange since it’s the most widely available solution.

(I think this is commendable policy, it lends credence to their previous anti-hybrid position being a simplicity expedient, and should probably lead to some retrospective about a lot of FUD from certain parties, but we don’t have time for that today.)

> Verify the use of RSA 3K³ or P-384 as the base size for roots when updating infrastructure.
>
> ³ 2K may be required for legacy support in certain instances.

The NSA knows updating PKIs to ML-DSA will not always be possible in a couple of weeks. (We’re working on it, but it’s nowhere near as available as X25519MLKEM768.) So it’s telling us what the stopgaps are: P-384 and RSA.

You should not delay the rollout of PQC, and if you can go to ML-DSA you should go to ML-DSA, but if that’s not an option, go to RSA 3072 or P-384, or if that’s not an option go to RSA 2048.

Again, this is a “get off 256-bit elliptic curves” advisory.

> Our current assessment, in consultation with these technology companies, is that recent SI advances do not present an immediate and widespread threat to that cryptography.

This is from a *different* press release, one that I think is not meant for “us” but for the general public. They are saying there is no need to panic buy ammo (correct), and one could interpret *immediate and widespread* as “the attack is barely practical, so it will take some time and few organizations have the money to run it.” That is, the threat might be immediate but not widespread (because it requires a lot of resources at the moment) but might become widespread in the future (if the attack improves).

## Ok, so now what?

Everywhere I have the authority/responsibility, I am discussing how to

1. drop 256-bit ECC key exchange ASAP (concretely, by moving to ML-KEM hybrids);
2. prepare to require ML-DSA or RSA 3072/P-384 for auth (which is hard, because auth is secure only once you don’t have *any* vulnerable anchors);
3. accelerate a full transition to ML-DSA and ML-KEM everywhere, prioritizing it over everything else in cryptography land (although RCEs might still matter more than cryptography);
4. plan contingencies in case attacks against ECC and/or RSA get better or materialize over the next weeks and months.

I regret not having enough time to do a full “what should you do” post, maybe in the coming days. In short: get your TLS connections to X25519MLKEM768, get your private PKI to ML-DSA (or RSA 3072/P-384 if you really can’t do it), get ready to rotate your WebPKI certificates and update your TLS/ACME stack, update OpenSSH to 10.6 and rotate to ssh-mldsa44-ed25519 keys.

In bocca al lupo.
