# Errata to standards and technical specifications

Date: 2026-12-15

An erratum addresses an issue found in a published standard, technical specification or Commission Implementing Regulation (CIR) that the EUDI Wallet relies on, such as an inconsistency, an ambiguous requirement or an outdated reference. It tells implementers how to read the affected text until the responsible body publishes a permanent fix.

This document lists the errata that the European Commission has published. For each erratum, it gives an overview of the issue and the erratum itself. The heading of each erratum links to its entry in the [Public Errata Registry](https://github.com/orgs/eu-digital-identity-wallet/projects/67), which also gives the affected version, the permanent fix and the status of the erratum.

The errata are grouped by the standard or regulation they apply to. An erratum that applies to more than one is listed under the first one named in its title.

**ETSI TS 119 472-1**

- [Derived PID and attestation types](#derived-pid-and-attestation-types)
- [Edition of ISO/IEC 18013-5](#edition-of-isoiec-18013-5)
- [SD-JWT version of reference \[5\]](#sd-jwt-version-of-reference-5)
- [Edition of non-specific references](#edition-of-non-specific-references)
- [Type Metadata and vct#integrity of SD-JWT VCs](#type-metadata-and-vctintegrity-of-sd-jwt-vcs)
- [Key binding of SD-JWT VC EAAs](#key-binding-of-sd-jwt-vc-eaas)
- [Public key in the cnf claim](#public-key-in-the-cnf-claim)
- [Administrative validity period of SD-JWT VC PIDs](#administrative-validity-period-of-sd-jwt-vc-pids)

**ETSI TS 119 472-2**

- [Trusted Authorities Query type](#trusted-authorities-query-type)
- [Matching of PID and attestation types in SD-JWT VC format](#matching-of-pid-and-attestation-types-in-sd-jwt-vc-format)
- [Format of the registration certificate](#format-of-the-registration-certificate)

**ETSI TS 119 472-3**

- [Grant types supported by PID/EAA Providers](#grant-types-supported-by-pideaa-providers)
- [Signed Pushed Authorization Requests](#signed-pushed-authorization-requests)
- [Token Status List version for the status of WIAs and KAs](#token-status-list-version-for-the-status-of-wias-and-kas)

**ETSI TS 119 475**

- [Claim path definition](#claim-path-definition)
- [Validation of the WRPRC](#validation-of-the-wrprc)
- [Data model inconsistencies](#data-model-inconsistencies)

**ETSI TS 119 602**

- [Editorial corrections in clause C.2.2 and Annexes F, G and H](#editorial-corrections-in-clause-c22-and-annexes-f-g-and-h)

**CIR (EU) 2024/2977**

- [Empty portrait when the user opts out](#empty-portrait-when-the-user-opts-out)

**CIR (EU) 2024/2979**

- [Signer of the revocation list certificate](#signer-of-the-revocation-list-certificate)

**CIR (EU) 2024/2982**

- [Disabling disclosure to the mediating API](#disabling-disclosure-to-the-mediating-api)

## [Derived PID and attestation types](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/684)

### Overview

Clause 5.2.1.2 of [ETSI TS 119 472-1 v1.2.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/284) requires the `vct` claim, but it does not say how a PID or attestation in SD-JWT VC format states that its type is derived from another type, for example a domestic PID type from the base type `urn:eudi:pid:1`. Without that, a Wallet Unit or Relying Party that asks for the base type cannot tell that a PID or attestation of a derived type satisfies the request.

The standard version 1.2.1 refers to a version of SD-JWT VC (draft -13) where the necessary rules for use of the `aka_vcts` claim when derived attestation type is used are still not in place. This has been fixed in later versions of SD-JWT VC.

### Erratum

Until the permanent fix is published, apply the following rule in addition to the requirements of clause 5.2.1.2:

> If a PID Provider or an Attestation Provider issues a PID or attestation in SD-JWT VC format whose type is derived from another type, it SHALL include the `aka_vcts` claim in that PID or attestation. The `aka_vcts` claim SHALL be an array of strings that contains each type from which the type in the `vct` claim is derived. The `aka_vcts` claim and the entries of its array SHALL NOT be selectively disclosable. A PID of a domestic type SHALL contain the value `urn:eudi:pid:1` in the `aka_vcts` claim.

EUDI Wallet conformance testing applies this reading.

Public entry: [eudi-doc-standards-and-technical-specifications#684](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/684)

## [Edition of ISO/IEC 18013-5](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/682)

### Overview

Reference [12] of [ETSI TS 119 472-1 v1.2.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/284) and reference [10] of [ETSI TS 119 472-2 v1.2.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/285) cite ISO/IEC 18013-5 without a date or an edition. Clause 2.1 of both standards says:

> For non-specific references, the latest version of the referenced document (including any amendments) applies.

The ISO/IEC-mdoc EAA realization in TS 119 472-1 and the ISO/IEC 18013-5 presentation profile in TS 119 472-2 therefore follow whichever edition of ISO/IEC 18013-5 is current at the time. When ISO publishes a new edition, the requirements of both standards change without any change to the standards or to the implementing regulations that reference them. Implementations and conformance test cases for mdoc then have no fixed baseline.

### Erratum

Until the permanent fix is published, read the references as follows:

1. **ETSI TS 119 472-1, reference [12]:** ISO/IEC 18013-5:2021, "Personal identification -- ISO-compliant driving licence -- Part 5: Mobile driving licence (mDL) application".
2. **ETSI TS 119 472-2, reference [10]:** ISO/IEC 18013-5:2021, "Personal identification -- ISO-compliant driving licence -- Part 5: Mobile driving licence (mDL) application".

Every requirement of these standards that cites these references applies to the 2021 edition of ISO/IEC 18013-5, not to a later edition.

EUDI Wallet conformance testing applies this reading.

Public entry: [eudi-doc-standards-and-technical-specifications#682](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/682)

## [SD-JWT version of reference \[5\]](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/680)

### Overview

Normative reference [5] of [ETSI TS 119 472-1 v1.2.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/284) points to the Internet-Draft draft-ietf-oauth-selective-disclosure-jwt-22 (May 2025). Since then, SD-JWT has been published as IETF RFC 9901 (November 2025).

Other documents of the EUDI Wallet framework already reference the published RFC:

| Document | Reference | SD-JWT version |
|---|---|---|
| ETSI TS 119 472-1 v1.2.1 (2026-02) | [5] | draft-ietf-oauth-selective-disclosure-jwt-22 |
| ETSI TS 119 472-2 v1.2.1 (2026-03) | [2] | IETF RFC 9901 |
| OpenID4VC HAIP 1.0 | [RFC9901] | IETF RFC 9901 |

Part 1 governs the attestation format and Part 2 governs presentation. The two parts are bound by different Implementing Regulations, so neither one takes precedence over the other. Implementers therefore cannot tell which SD-JWT version to follow when they issue and present the same attestation.

### Erratum

Until the permanent fix is published, read reference [5] as follows:

> [5] IETF RFC 9901: "Selective Disclosure for JSON Web Tokens".

Every requirement of ETSI TS 119 472-1 that refers to reference [5] applies to IETF RFC 9901, and not to draft-ietf-oauth-selective-disclosure-jwt-22. This matches ETSI TS 119 472-2 and HAIP 1.0.

EUDI Wallet conformance testing applies this reading.

Public entry: [eudi-doc-standards-and-technical-specifications#680](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/680)

## [Edition of non-specific references](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/704)

### Overview

Clause 2.1 of [ETSI TS 119 472-1 v1.2.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/284), [ETSI TS 119 472-2 v1.2.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/285) and [ETSI TS 119 472-3 v1.1.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/398) says:

> For non-specific references, the latest version of the referenced document (including any amendments) applies.

Several normative references of these standards have no date, edition or version:

| Referenced document | Referenced by | Used for |
|---|---|---|
| ISO/IEC 18013-5 | TS 119 472-1 [12], TS 119 472-2 [10] | mdoc namespaces, data elements, `DeviceResponse`, reader authentication |
| ISO/IEC 23220-2 | TS 119 472-1 [13] | generic eID namespace and encoding rules |
| ETSI TS 119 612 | TS 119 472-2 [12] | `etsi_tl` trust anchor resolution |
| ETSI TS 119 475 | TS 119 472-2 [14], TS 119 472-3 [4] | registration certificate claims, provider identifier and entitlements |
| ETSI TS 119 472-1 | TS 119 472-2 [5], TS 119 472-3 [3] | the attestation formats that the presentation and issuance profiles build on |

The implementing regulations reference these standards at a specific version. Through the non-specific references, however, the requirements still follow whichever version of the referenced documents is current at the time. When a new version is published, the requirements change without any change to the standards or to the implementing regulations. Implementations and conformance test cases then have no fixed baseline.

This is also the case for ETSI TS 119 475: CIR (EU) 2025/848 names V1.2.1 (2026-03), but TS 119 472-2 and TS 119 472-3 reference it without a version.

### Erratum

Until the permanent fix is published, read the non-specific references in ETSI TS 119 472-1, ETSI TS 119 472-2 and ETSI TS 119 472-3 as follows:

1. **ISO/IEC 18013-5:** the 2021 edition, ISO/IEC 18013-5:2021. This is the same reading as the erratum for #3599.
2. **ETSI TS 119 612:** V2.4.1 (2025-08).
3. **ETSI TS 119 475:** V1.2.1 (2026-03), the version named by CIR (EU) 2025/848.
4. **ISO/IEC 23220-2:** the 2026 edition, ISO/IEC 23220-2:2026.
5. **ETSI TS 119 472-1:** V1.2.1 (2026-02), the version named by CIR (EU) 2024/2979.

Every requirement of these standards that cites these references applies to the edition or version above, not to a later one.

EUDI Wallet conformance testing applies this reading.

Public entry: [eudi-doc-standards-and-technical-specifications#704](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/704)

## [Type Metadata and vct#integrity of SD-JWT VCs](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/693)

### Overview

Clause 5.2.1.2 of [ETSI TS 119 472-1 v1.2.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/284) reads:

> EAA-5.2.1.2-01: A SD-JWT VC EAA shall include the vct claim as specified in IETF SD-JWT VC [3], which shall implement the semantics specified in clause 4.2.1.2 of the present document, and that shall be associated to the SD-JWT VC Type Metadata.
>
> EAA-5.2.1.2-02: The vct claim shall point to the SD-JWT VC Type Metadata.
>
> EAA-5.2.1.2-03: A SD-JWT VC EAA shall incorporate the claim vct#integrity as specified in IETF SD-JWT VC [3], clause 6.

Section 4 of the Annex to [CIR (EU) 2024/2977](http://data.europa.eu/eli/reg_impl/2024/2977/oj), as replaced by Annex I to [CIR (EU) 2026/1731](http://data.europa.eu/eli/reg_impl/2026/1731/oj), applies clause 5 of the standard to SD-JWT VC PIDs, so these requirements also apply to PIDs with the base type `urn:eudi:pid:1`.

In SD-JWT VC, Type Metadata and the `vct#integrity` claim are optional. The `vct#integrity` claim is the hash of the Type Metadata document of the type, so it can only be computed over a published, final document. No Type Metadata document is published for `urn:eudi:pid:1`, no text designates a publisher for it, and no retrieval method is defined for URN types. The same applies to any other attestation type without a Type Metadata document.

A PID Provider or EAA Provider therefore cannot meet EAA-5.2.1.2-02 and EAA-5.2.1.2-03, and Wallets and Relying Parties cannot verify them.

### Erratum

Until ETSI revises clause 5.2.1.2, read it as follows:

> The following do not apply to PIDs and attestations in SD-JWT VC format: the words "and that shall be associated to the SD-JWT VC Type Metadata" in EAA-5.2.1.2-01, and the requirements EAA-5.2.1.2-02 and EAA-5.2.1.2-03. The `vct` claim remains required. The `vct#integrity` claim is optional, as in SD-JWT VC, and a type does not need a Type Metadata document.

EUDI Wallet conformance testing applies this reading.

Public entry: [eudi-doc-standards-and-technical-specifications#693](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/693)

## [Key binding of SD-JWT VC EAAs](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/669)

### Overview

Requirement EAA-5.5-01 of [ETSI TS 119 472-1 v1.2.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/284) says that an SD-JWT VC EAA "should" incorporate the `cnf` claim. Version 1.1.4 changed this from "shall" to "should" on purpose, so that an EAA can bind its attributes to the subject without a key (clause 4.5, NOTE 2).

The requirement does not say when the claim is needed. An EAA that is meant to be key bound can therefore leave out the `cnf` claim, or express key binding in another way. This leads to security and interoperability problems. The intent is two kinds of EAA, key bound and not key bound, and the requirement should reflect that.

### Erratum

Until the permanent fix is published, read EAA-5.5-01 as follows:

1. An SD-JWT VC EAA that is key bound **shall** incorporate the `cnf` claim as specified in IETF SD-JWT, implementing the semantics specified in clause 4.5.
2. An SD-JWT VC EAA that is not key bound **shall not** incorporate the `cnf` claim.

EUDI Wallet conformance testing applies this reading.

Public entry: [eudi-doc-standards-and-technical-specifications#669](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/669)

## [Public key in the cnf claim](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/691)

### Overview

Requirement EAA-5.5-02 of [ETSI TS 119 472-1 v1.2.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/284) reads:

> EAA-5.5-02: The cnf claim may only contain either a representation of the EAA subject public key or a representation of the EAA subject certificate as specified in IETF RFC 7800 [14].

Requirements EAA-5.5-03 to EAA-5.5-05 then describe how the EAA subject certificate is represented, with the `x5c`, `x5t#S256` or `x5u` parameters of IETF RFC 7517. Requirement EAA-5.5-06 recommends that the `cnf` claim contains the EAA subject public key.

This raises three problems:

- IETF RFC 7800 does not define a representation of a certificate. A certificate can only be carried indirectly, inside a JWK.
- The text does not say what the EAA subject certificate is, who issues it, or what its profile is.
- Wallets send the key to bind during issuance as a JWK, in the proofs of OpenID4VCI 1.0. There is no certificate to put in the `cnf` claim, and it is unclear which component would serve the `x5u` URL.

Implementations and test cases can therefore read clause 5.5 in different ways.

### Erratum

Until the permanent fix is published, read clause 5.5 as follows:

> The `cnf` claim contains the EAA subject public key as a `jwk` member (IETF RFC 7800, clause 3.2), which HAIP 1.0 (clause 6.1) already requires for key-bound credentials. The certificate representations of EAA-5.5-03 to EAA-5.5-05 are not used.

EUDI Wallet conformance testing applies this reading.

Public entry: [eudi-doc-standards-and-technical-specifications#691](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/691)

## [Administrative validity period of SD-JWT VC PIDs](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/688)

### Overview

Section 4 of the Annex to [CIR (EU) 2024/2977](http://data.europa.eu/eli/reg_impl/2024/2977/oj), as replaced by Annex I to [CIR (EU) 2026/1731](http://data.europa.eu/eli/reg_impl/2026/1731/oj), applies clause 5 of [ETSI TS 119 472-1 v1.2.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/284) to SD-JWT VC PIDs, and excludes only clauses 5.2.2, 5.2.4 and 5.2.5. Clause 5.2.7.2 therefore applies to PIDs:

> EAA-5.2.7.2-01: A SD-JWT VC EAA may include the adm_nbf claim.
>
> EAA-5.2.7.2-03: A SD-JWT VC EAA may include the adm_exp claim.
>
> EAA-5.2.7.2-05: A SD-JWT VC EAA either shall contain both the adm_nbf and the adm_exp claims, or shall not contain any of them.
>
> EAA-5.2.7.2-06: The content of adm_nbf and adm_exp claims shall be a NumericDate, specified in IETF RFC 7519.

However, Table 8 of the Annex of [CIR (EU) 2024/2977](http://data.europa.eu/eli/reg_impl/2024/2977/oj) defines the same semantics (to wit, the beginning and end of the administrative validity period of the PID) a second time, with the `date_of_issuance` and `date_of_expiry` claims. They are strings in the ISO 8601-1 `YYYY-MM-DD` format, not numbers, and each is optional on its own. The Annex does not mention `adm_nbf` or `adm_exp`.

An SD-JWT VC-based PID can therefore carry its administrative validity period in two pairs of claims, with different precision and different presence rules. Nothing says which pair applies when they differ. PID Providers, Wallets and Relying Parties can therefore read the requirements in different ways.

### Erratum

Until the permanent fix is published, read clause 5.2.7.2 as void.

SD-JWT VC PIDs do not use the `adm_nbf` and `adm_exp` claims. Their administrative validity period is carried by the `date_of_issuance` and `date_of_expiry` claims of Table 8 of the Annex to [CIR (EU) 2024/2977](http://data.europa.eu/eli/reg_impl/2024/2977/oj).

EUDI Wallet conformance testing applies this reading.

Public entry: [eudi-doc-standards-and-technical-specifications#688](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/688)

## [Trusted Authorities Query type](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/672)

### Overview

Requirement OIDFVP-HAIP-COMMON-REQ-RO-17 in clause 6.3.2.2 of [ETSI TS 119 472-2 v1.2.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/285) reads:

> OIDFVP-HAIP-COMMON-REQ-RO-17: The Authority Key Identifier shall use the ETSI trusted Lists (specified in ETSI TS 119 612 [12]) mechanism ("etsi_tl" type).

OpenID4VP 1.0 defines the Authority Key Identifier (`aki`) and the ETSI Trusted List (`etsi_tl`) as two different types of Trusted Authorities Query, in clauses 6.1.1.1 and 6.1.1.2. The requirement names one type and requires the identifier of the other, so implementations and conformance test cases can read it in more than one way.

Clause 5 of OpenID4VC HAIP 1.0, which TS 119 472-2 builds on, requires support for the Authority Key Identifier (`aki`) based Trusted Authorities Query (`trusted_authorities`) for DCQL. Only a reading with the `aki` type matches HAIP 1.0.

### Erratum

Until the permanent fix is published, read OIDFVP-HAIP-COMMON-REQ-RO-17 as follows, as in HAIP 1.0 clause 5:

> OIDFVP-HAIP-COMMON-REQ-RO-17: The Authority Key Identifier shall use the **`aki`** type.

The `aki` type is the Authority Key Identifier type of the Trusted Authorities Query defined in clause 6.1.1.1 of OpenID4VP 1.0.

EUDI Wallet conformance testing applies this reading.

Public entry: [eudi-doc-standards-and-technical-specifications#672](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/672)

## [Matching of PID and attestation types in SD-JWT VC format](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/681)

### Overview

In a DCQL Credential Query for an SD-JWT VC, the Relying Party lists the requested types in the `vct_values` parameter. OpenID4VP 1.0, clause B.3.5, lets the Wallet return a Credential that inherits from one of the requested types:

> The Wallet MAY return Credentials that inherit from any of the specified types, following the inheritance logic defined in [I-D.ietf-oauth-sd-jwt-vc].

#### Case example - PID presentation request

For a PID the clause B.3.5 means that a Relying Party can request the type `urn:eudi:pid:1` and receive a PID of a domestic type, for example `urn:eudi:pid:de:1`.

[ETSI TS 119 472-2 v1.2.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/285) profiles OpenID4VP 1.0 for the EUDI Wallet, but it does not profile the `vct_values` parameter or this inheritance. It does not say whether the Wallet has to support it, how the Relying Party can match a domestic type for a request against the base type, or what happens when the relationship between the types cannot be established. Wallets and Relying Parties can therefore match types in different ways, and a PID or attestation that one side matches cannot be reliably matched by the other.

### Erratum

Until the permanent fix is published, apply the following rule to PIDs and attestations in SD-JWT VC format:

> If a Wallet Unit or a Relying Party requests issuance or presentation of a PID or attestation in SD-JWT VC format, it SHALL treat the type of the issued or presented PID or attestation as matching the requested type if the requested type equals the `vct` value or one of the `aka_vcts` values in the issued or presented PID or attestation.
>
> If a Wallet Unit receives a presentation request for a PID or attestation in SD-JWT VC format, it SHALL treat a PID or attestation as matching a requested type if that type equals the `vct` value or one of the `aka_vcts` values in that PID or attestation.
>
> Note: If the type matches, this does not imply that a Wallet Unit or Relying Party is obliged to accept the PID or attestation. The Wallet Unit or Relying Party will perform other checks as well before accepting the PID or attestation.

The `aka_vcts` claim and this matching rule are defined in clause 2.2.2.2 of SD-JWT VC draft-27 (the claim exists from draft-18). With draft-13, which ETSI TS 119 472-1 references, it is an additional claim as allowed by clause 3.2.2.3. It lists the additional types of the credential, so a PID of a domestic type lists `urn:eudi:pid:1` in it.

EUDI Wallet conformance testing applies this rule.

Public entry: [eudi-doc-standards-and-technical-specifications#681](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/681)

## [Format of the registration certificate](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/694)

### Overview

Requirement OIDFVP-HAIP-COMMON-REQ-RO-16 of [ETSI TS 119 472-2 v1.2.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/285) reads:

> The value of the data member of the element in the verifier_info array enclosing the registration certificate shall be the base64url encoding of the serialized RP registration certificate.

The analogous requirement ISS-MDATA-REG_CERT-4.2.3-06 of [ETSI TS 119 472-3 v1.1.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/398) reads:

> The value of the data member of the element in the issuer_info array parameter that contains the PID/EAA Provider's registration certificate shall be the registration certificate of the PID/EAA Provider.

This raises two problems:

- ETSI EN 319 475 defines the registration certificate either as a JWT or as a CWT. A JWT is already base64url encoded (IETF RFC 7519). TS 119 472-2 therefore asks a Relying Party to base64url encode it a second time, while TS 119 472-3 does not. Verifiers and Wallets read OIDFVP-HAIP-COMMON-REQ-RO-16 in different ways, which harms interoperability.
- Neither standard says which of the two formats is used where. For mdoc requests according to ISO/IEC 18013-5 (requirement ISO/IEC 18013-REQ-08 of TS 119 472-2, `euWrprc` label) and for the JSON-based OpenID4VP Authorization Request and Credential Issuer metadata, the format is left open.

### Erratum

Until the permanent fix is published, read the requirements as follows.

ETSI TS 119 472-2, OIDFVP-HAIP-COMMON-REQ-RO-16:

> The value of the `data` member of the element in the `verifier_info` array enclosing the registration certificate shall be a RP registration certificate of the Relying Party in JWT format, as specified in ETSI EN 319 475.
>
> NOTE 1: According to ETSI EN 319 475, the registration certificate is either a JWT or a CWT. The above requirement mandates the use of a JWT-formatted registration certificate in an Authorization Request.
>
> NOTE 2: According to RFC 7519, all three parts of a JWT are always base64 url encoded. Therefore, the Relying Party does not need to base64 url-encode the registration certificate before including it in the `data` member.

ETSI TS 119 472-2, ISO/IEC 18013-REQ-08:

> The CBOR byte string mapped to the "euWrprc" label shall contain a RP registration certificate of the Relying Party in CWT format, as specified in ETSI EN 319 475.
>
> NOTE: According to ETSI EN 319 475, the registration certificate is either a JWT or a CWT. The above requirement mandates the use of a CWT-formatted registration certificate in an mdoc request according to ISO/IEC 18013-5.

ETSI TS 119 472-3, ISS-MDATA-REG_CERT-4.2.3-06:

> The value of the `data` member of the element in the `issuer_info` array parameter that contains the PID/EAA Provider's registration certificate shall be a registration certificate of the PID/EAA Provider in JWT format, as specified in ETSI EN 319 475.
>
> NOTE 1: According to ETSI EN 319 475, the registration certificate is either a JWT or a CWT. The above requirement mandates the use of a JWT-formatted registration certificate in the Credential Issuer metadata.
>
> NOTE 2: According to RFC 7519, all three parts of a JWT are always base64 url encoded. Therefore, the Relying Party does not need to base64 url-encode the registration certificate before including it in the `data` member.

EUDI Wallet conformance testing applies this reading.

Public entry: [eudi-doc-standards-and-technical-specifications#694](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/694)

## [Grant types supported by PID/EAA Providers](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/671)

### Overview

Clause 4 of OpenID4VC HAIP 1.0 requires both the Wallet and the Credential Issuer to support the authorization code flow, and clause 4.2 of HAIP 1.0 requires the Grant Type `authorization_code` in the Credential Offer. [ETSI TS 119 472-3 v1.1.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/398) builds on HAIP 1.0 and requires PID/EAA Providers to follow its Issuer requirements, unless the standard specifies otherwise (GEN-REQ-4.1-02).

Two requirements of the standard specify otherwise:

> GEN-REQ-4.1-04: PID/EAA Providers implementing the protocol defined in clause 4 and its subclauses of the present document, shall implement at least one of the following flows: the Authorisation Code Flow as specified in clause 3.4 of OpenID4VCI [2], or the Pre-Authorised Code Flow as specified in clause 3.5 of OpenID4VCI [2].

> ISS-CRED-OFFER-4.3-01: PID/EAA Providers shall support at least one of the following Grant Types: "authorisation_code" or "urn:ietf:params:oauth:grant-type:pre-authorised_code", as defined in clause 4.1.1 of OpenID4VCI [2].

A PID/EAA Provider that supports only the Pre-Authorised Code Flow therefore conforms to TS 119 472-3 but not to HAIP 1.0. It is not clear whether the standard means to make the Authorization Code Flow optional, against HAIP 1.0, or only means that the Pre-Authorized Code Flow may be supported in addition. Implementations and conformance test cases can read the requirements either way.

### Erratum

Until the permanent fix is published, read GEN-REQ-4.1-04 and ISS-CRED-OFFER-4.3-01 as follows, as in HAIP 1.0 clause 4:

1. **GEN-REQ-4.1-04:** PID/EAA Providers implementing the protocol defined in clause 4 and its subclauses **shall** implement the Authorization Code Flow as specified in clause 3.4 of OpenID4VCI, and **may** additionally implement the Pre-Authorized Code Flow as specified in clause 3.5 of OpenID4VCI.
2. **ISS-CRED-OFFER-4.3-01:** PID/EAA Providers **shall** support the Grant Type `authorization_code`, and **may** additionally support the Grant Type `urn:ietf:params:oauth:grant-type:pre-authorized_code`, as defined in clause 4.1.1 of OpenID4VCI.

EUDI Wallet conformance testing applies this reading.

Public entry: [eudi-doc-standards-and-technical-specifications#671](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/671)

## [Signed Pushed Authorization Requests](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/703)

### Overview

Clause 4.4.2 of [ETSI TS 119 472-3 v1.1.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/398) profiles the Pushed Authorization Request (PAR) that a Wallet sends to a PID Provider or EAA Provider. The Wallet is authenticated by its Wallet Instance Attestation (WIA) and the proof of possession of the WIA (requirements AUTH-REQ-4.4.2-01 and AUTH-REQ-4.4.2-02).

IETF RFC 9126 lets a Pushed Authorization Request carry its parameters either directly or in a signed request object (IETF RFC 9101). The clause does not say whether a Wallet may or must use a signed request object, and it does not say which key the Wallet signs it with or which key the PID/EAA Provider verifies it with.

Both options are therefore allowed, but the signed one cannot be implemented in an interoperable way, and a test cannot say what a Wallet and a PID/EAA Provider are expected to do.

### Erratum

Until the permanent fix is published, read clause 4.4.2 as follows:

> The Pushed Authorization Request must be sent and processed as described in paragraph 2.1 of RFC 9126, using the WIA and its proof of possession (AUTH-REQ-4.4.2-01 and AUTH-REQ-4.4.2-02), as the client authentication mechanism. A Wallet must not send Pushed Authorization Requests with signed request object. PID/EAA Providers must not require Pushed Authorization Request with signed request object.

EUDI Wallet conformance testing applies this reading.

Public entry: [eudi-doc-standards-and-technical-specifications#703](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/703)

## [Token Status List version for the status of WIAs and KAs](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/689)

### Overview

A wallet unit attestation comprises one or more Wallet Instance Attestations (WIA) and one or more Key Attestations (KA). Both carry a reference to a status list:

| Component | Status claim | Status list reference taken from |
|---|---|---|
| Wallet Instance Attestation (WIA) | `client_status` | OpenID4VCI 1.0, Appendix E |
| Key Attestation (KA) | `key_storage_status` | OpenID4VCI 1.0, Appendix D.1 |

For PIDs and EAAs, CIR (EU) 2024/2979 sets the Token Status List at **draft-ietf-oauth-status-list-20**. For the WIA and the KA, the format of the status list reference comes from [OpenID4VCI 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html), which [ETSI TS 119 472-3 v1.1.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/398) profiles. OpenID4VCI 1.0 references **draft-ietf-oauth-status-list-12**.

A Wallet Provider would therefore publish status lists for its WIAs and KAs at draft-12 while it consumes status lists for PIDs and EAAs at draft-20. The two drafts differ on normative points, such as the handling of an index out of the bounds of the list, the order of validation, and the tagging of CWT Status List Tokens. Nothing in the texts tells implementers and authors of test cases which draft applies where.

### Erratum

Until the permanent fix is published, read the status references of the WIA and the KA as follows:

> Apply draft-ietf-oauth-status-list-20 also to the status references of the WIA (`client_status`) and the KA (`key_storage_status`), as for PIDs and EAAs.

EUDI Wallet conformance testing applies this reading.

Public entry: [eudi-doc-standards-and-technical-specifications#689](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/689)

## [Claim path definition](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/670)

### Overview

Section B.2.10 of [ETSI TS 119 475 v1.2.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/287) defines the claim path more narrowly than OpenID4VP 1.0 Section 7 and EC TS5. As a result, some claim paths that are valid under those specifications are not valid under ETSI TS 119 475 v1.2.1, which limits the DCQL claim paths a Wallet-Relying Party Registration Certificate can contain and creates interoperability issues.

For example, this claim path is valid under OpenID4VP 1.0 and EC TS5:

```json
{
  "path": ["nationalities", null]
}
```

### Erratum

Until the permanent fix is published, treat the claim path in Section B.2.10 as a claims path pointer as defined in OpenID4VP 1.0 Section 7: a non-empty array of strings, nulls and non-negative integers.

The correct JSON definition of the claim object and its path attribute is:

```json
"Claim": {
  "type": "object",
  "properties": {
    "path": {
      "type": "array",
      "minItems": 1,
      "items": {
        "oneOf": [
          { "type": "string" },
          { "type": "integer", "minimum": 0 },
          { "type": "null" }
        ]
      },
      "description": "A non-empty array of strings, nulls and non-negative integers"
    }
  }
}
```

Public entry: [eudi-doc-standards-and-technical-specifications#670](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/670)

## [Validation of the WRPRC](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/705)

### Overview

CIR (EU) 2024/2982, as amended by CIR (EU) 2026/1731, Article 3(4), requires wallet units to authenticate and validate the wallet-relying party registration certificate (WRPRC). [ETSI TS 119 475 v1.2.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/287) specifies the content of the WRPRC, but it does not define a validation procedure. It is therefore unclear when a WRPRC is valid.

Some checks are obvious, such as the signature. Others are essential for the meaning of the certificate, such as matching the relying party identifier with the wallet-relying party access certificate (WRPAC), or the role in relation to the interface. Other elements are less critical, such as a missing `privacy_policy`. Without a common reading, wallet units may apply different interpretations, which causes interoperability, security and user experience issues.

### Erratum

Until ETSI specifies a validation procedure, read the authentication and validation of a WRPRC as follows:

1. The authentication and validation of a WRPRC shall include checks on the following:
    - A. the structure of the WRPRC is well-formed (i.e., it is a JWT complying with RFC 7519 or a CWT complying with RFC 8392).
    - B. the payload of the WRPRC is correctly formatted (i.e., it is a valid JSON (RFC 8259) object or CBOR (RFC 8949) object, containing the claims as specified in ETSI TS 119 475 section 5.2.4.
    - C. the signature of the WRPRC is valid and uses an acceptable algorithm, where the acceptable algorithm is ECDSA using either NIST P-256, P-384 or P-521 as applicable curve.
    - D. the WRPRC is not expired (per the `exp` claim in the WRPRC).
    - E. the WRPRC is not revoked (based on the status list linked to from the WRPRC).
    - F. the signing certificate of the WRPRC is valid, based on a full X.509 validation as defined in RFC 5280. The signing certificate or its valid signing hierarchy can be validated using a trust anchor on the WRPRC Providers LoTE  (called 'provider of wallet-relying party registration certificates' in CIR 2025/848).
    - G. one of either:
        1. the `sub` field of the WRPRC is equal to the `organizationIdentifier` attribute - or equal to the `serialNumber` attribute of the Subject field in case of a natural person - of the WRPAC presented in the same presentation request or in the same Credential Issuer metadata.
        2. the `intermediary.sub` of the WRPRC is equal to the `organizationIdentifier` (or as with 1. above, equal to the `serialNumber` for a natural person) attribute of the Subject field of the WRPAC presented in the same presentation request or in the same Credential Issuer metadata.
2. Validation of a WRPRC shall furthermore include checks on the following:
    - A. The entitlement matches (one of the) expected value(s) for the relevant interaction of usage of the WRPRC. That is:
        - i. for a presentation interaction, any of the values defined in ETSI TS 119 475 annex A.2.
        - ii. for an issuance interaction, any of the values defined in ETSI TS 119 475 annex A.2.2-A.2.5.
        - iii. for a signature interaction, any of the values defined in ETSI TS 119 475 annex A.2.6, A.2.7 or A.2.10.
        - iv. for a remote signature interaction, any of the values defined in ETSI TS 119 475 annex A.2.8 or A.2.9.
    - B. For presentation: the WRPRC contains a `credentials` and a `purpose` element.
    - C. For issuance: the WRPRC contains a `provides_attestations` element.
3. The wallet shall validate that all claims of a WRPRC that are mandatory according to ETSI TS 119 475 are present and are correctly formatted, so that it can present all relevant information to the user.

Note: ETSI TS 119 475 annex B contains RP attributes with an indicated multiplicity. Some of these attributes are alternatives, and presence is conditional. Wallets are not required to validate the presence and formatting of these claims. The CIR remains leading for presence of information to be made available to a user. The EC will request ETSI to change the multiplicity column of these claims to Conditional.

EUDI Wallet conformance testing applies this reading.

Public entry: [eudi-doc-standards-and-technical-specifications#705](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/705)

## [Data model inconsistencies](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/679)

### Overview

The data model of [ETSI TS 119 475 v1.2.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/287) and the JSON representation of the Wallet-Relying Party Registration Certificate (WRPRC) do not match in two places. Implementations can therefore encode the same WRPRC in different ways, which creates interoperability issues.

**1. Multiplicity of single-valued attributes.** Annex B gives these attributes a multiplicity that allows more than one value, which suggests a JSON array:

| Class | Attribute | JSON claim | Multiplicity | Type |
|---|---|---|---|---|
| B.2.3 LegalPerson | `legalName` | `sub_ln` | `[1..*]` | `string` |
| B.2.1 WalletRelyingParty | `supportURI` | `support_uri` | `[1..*]` | `string` |
| B.2.2 LegalEntity | `email` | `email` | `[0..*]` | `string` |
| B.2.2 LegalEntity | `phone` | `phone` | `[0..*]` | `string` |

The example in Annex C uses a single string for each of them:

```json
"sub_ln": "Example Company GmbH",
"support_uri": "https://example.com/support",
"supervisory_authority": {
  "email": "supervisory@dpa.com",
  "phone": "+49 123 4567890"
}
```

The standard does not say how a multiplicity in Annex B maps to a JSON type, so a WRPRC can carry these claims either as strings or as arrays.

**2. Name of the intermediary.** Table 10 in clause 5.2.4 defines the `intermediary` claim with the subfields `sub` and `sname`. The example in Annex C uses `sub` and `name`:

```json
"intermediary": { "sub": "LEIXG-INTERMEDIARY-1234567890", "name": "Intermediary Services Ltd." }
```

Requirement GEN-5.2.4-09 in clause 5.2.4 reads:

> GEN-5.2.4-09: If the WRPRC is issued to a WRP acting through an intermediary, the WRPRC shall include the field act.sub that matches the semantic identifier of the intermediary as specified in clause 5.1.

Table 10 carries the identifier of the intermediary in `intermediary.sub`, and the example in Annex C has no `act` claim. The identifier of the intermediary is therefore required in two different claims.

### Erratum

Until the permanent fix is published, read ETSI TS 119 475 v1.2.1 as follows:

1. `legalName` (`sub_ln`), `supportURI` (`support_uri`), and `email` and `phone` of `LegalEntity` (for example in `supervisory_authority`) are single-valued. Each is a JSON string, not an array, as in the example in Annex C.
2. The name of the intermediary is carried in `intermediary.name`, not `intermediary.sname`, as in the example in Annex C. GEN-5.2.4-09 reads as follows:

    > GEN-5.2.4-09: If the WRPRC is issued to a WRP acting through an intermediary, the WRPRC shall include the field **intermediary.sub** that matches the semantic identifier of the intermediary as specified in clause 5.1.

EUDI Wallet conformance testing applies this reading.

Public entry: [eudi-doc-standards-and-technical-specifications#679](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/679)

## [Editorial corrections in clause C.2.2 and Annexes F, G and H](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/683)

### Overview

[ETSI TS 119 602 v1.1.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/278) contains editorial errors in its EU list profiles. Most of them are copy and paste errors in the service type descriptions. One affects a URI that implementations have to reproduce exactly.

### Erratum

Until the permanent fix is published, read the text as follows:

1. **Table F.3, service type identifier, item a):** the correct URI is `"http://uri.etsi.org/19602/SvcType/WRPAC/Issuance"`. The closing quotation mark is missing in the published standard.
2. **Table G.3, service type identifier, items a) and b):** the published standard describes WRPRC/Issuance as the service under which "wallet relying parties **access** certificates" are issued, and WRPRC/Revocation as providing validity status information on "wallet relying party **access** certificates". In both items, read "access certificates" as "**registration** certificates".
3. **Table H.3, service type identifier, item b):** the published standard describes SvcType/PubEAA/Revocation as "providing validity status information on **wallet relying party access certificates**". Read it as "providing validity status information on **electronic attestations of attributes**".
4. **Clause C.2.2 and Table G.1:** the published URI `http://uri.etsi.org/19602/WRPRCrovidersList/StatusDetn/EU` is missing a "P" compared with the WRPACProvidersList and PubEAAProvidersList forms in the same clause. This erratum does not correct the URI. Since this is a registered URI, the typo is **normative as published**. Keep using the URI exactly as published until ETSI publishes a correction, so that implementations stay interoperable. The other two URIs of this profile, for `LoTEType` and `SchemeTypeCommunityRules`, are spelled with the "P" and are not affected.
5. **Clause G.0:** this clause does not cite CIR (EU) 2024/2980, unlike clauses D.0, E.0, F.0 and I.0. This does not change any requirement.

Public entry: [eudi-doc-standards-and-technical-specifications#683](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/683)

## [Empty portrait when the user opts out](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/687)

### Overview

Table 1 of the Annex to [CIR (EU) 2024/2977](http://data.europa.eu/eli/reg_impl/2024/2977/oj), as replaced by Annex I to [CIR (EU) 2026/1731](http://data.europa.eu/eli/reg_impl/2026/1731/oj), makes the portrait a mandatory attribute of the PID, except where the user opts out. Member States may give the user that option, and where the user opts out, "Member States shall set the value empty."

Neither PID format defines an empty portrait:

| PID format | Element | Encoding in the Annex | Problem |
|---|---|---|---|
| mdoc (Table 6) | `portrait` | bstr | A zero-length bstr is a valid bstr, but it is not "encoded image data" as Table 1 defines the value. |
| SD-JWT VC (Table 7) | `picture` | string, data URL containing a base64-encoded portrait in JPEG format | An empty string is not a data URL, and a data URL without payload contains no portrait. |

Leaving the element out is not an option either, since the attribute is mandatory and the Annex says to set the value empty.

The representation is defined only in the ARF. Requirement PID_03 of ARF 3.0.0 says that the PID Provider includes the portrait as an empty JSON string or CBOR bstr, and the PID Rulebook points to PID_03. The ARF is not binding, so PID Providers may represent the opt-out in different ways, and Wallets and Relying Parties cannot tell an opt-out from a defective PID.

### Erratum

Until the permanent fix is published, read the rule "Where the user opts out of the inclusion of the portrait, Member States shall set the value empty" as follows:

1. The PID keeps the portrait element, with an empty value.
2. In mdoc PIDs, `portrait` is a zero-length `bstr`.
3. In SD-JWT VC PIDs, `picture` is an empty string.

This is the representation defined in ARF requirement PID_03. The value keeps the type of the element, `bstr` or `string` respectively.

EUDI Wallet conformance testing applies this reading.

Public entry: [eudi-doc-standards-and-technical-specifications#687](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/687)

## [Signer of the revocation list certificate](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/686)

### Overview

Requirement EAA-6.2.10.1-06.2 in Annex II to [CIR (EU) 2024/2979](http://data.europa.eu/eli/reg_impl/2024/2979/oj), as replaced by Annex IV to [CIR (EU) 2026/1731](http://data.europa.eu/eli/reg_impl/2026/1731/oj), reads:

> EAA-6.2.10.1-06.2: Where the certificate element is not present, the top-level certificate in the x5chain element in the MSO revocation list structure shall be signed or sealed by the certificate used to sign the certificate in the x5chain element of the MSO.

The x5chain element of the MSO can contain more than one certificate. The requirement does not say which of them is meant by "the certificate in the x5chain element of the MSO", so implementations and conformance test cases can read it in more than one way.

Only one reading works: the certificate that signs the top-level certificate of the revocation list is the one that signs the top-level certificate in the x5chain element of the MSO.

### Erratum

Until the permanent fix is published, read EAA-6.2.10.1-06.2 as follows:

> EAA-6.2.10.1-06.2: Where the certificate element is not present, the top-level certificate in the x5chain element in the MSO revocation list structure shall be signed or sealed by the certificate used to sign the **top-level** certificate in the x5chain element of the MSO.

EUDI Wallet conformance testing applies this reading.

Public entry: [eudi-doc-standards-and-technical-specifications#686](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/686)

## [Disabling disclosure to the mediating API](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/702)

### Overview

Annex II to [CIR (EU) 2024/2982](http://data.europa.eu/eli/reg_impl/2024/2982/oj), as amended by Annex XII to [CIR (EU) 2026/1731](http://data.europa.eu/eli/reg_impl/2026/1731/oj), requires a global user setting to disable the disclosure of stored attestations to the mediating API, for both API-mediated presentation profiles. The two requirements say different things about what happens when the setting disables disclosure:

> ISO/IEC 18013-ADD-API-04: [...] When this setting is disabled, the EUDI Wallet shall not advertise or respond to the API-mediated presentation or issuance requests.
>
> OIDFVP-HAIP-ADD-API-04: [...] When this setting is set to disabled disclosure, the EUDI Wallet should subsequently enable the User to select individual attestations to be disclosed to the mediating API.

[ETSI TS 119 472-2 v1.2.1](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/285) has only OIDFVP-HAIP-ADD-API-04, with the first wording. The CIR adapts it to the second wording and adds the ISO/IEC 18013-5 requirement with the first wording. The adaptations of clauses 5.4.2 and 6.5.2 of the standard were made late in the drafting, and the difference is not intentional.

For an attestation that a Wallet can present with both profiles, the requirements conflict. After the User disables disclosure and then selects that attestation, the OpenID4VP requirement recommends disclosing it, while the ISO/IEC 18013-5 requirement forbids the Wallet to respond to any API-mediated request. Neither requirement matches the intended behaviour, which ARF requirements OIA_08e and OIA_08f describe in the same way for both profiles.

### Erratum

Until the permanent fix is published, read ISO/IEC 18013-ADD-API-04 and OIDFVP-HAIP-ADD-API-04 identically, as follows:

- OIDFVP-HAIP-ADD-API-04

    > The EUDI Wallet shall provide a global user setting to disable the disclosure of stored EAAs via the mediating API. When this setting is set to disable disclosure, the EUDI Wallet shall not disclose the presence of stored EAAs to the mediating API. Moreover, the EUDI Wallet should subsequently enable the User to select individual attestations to be disclosed to the mediating API.

- ISO/IEC 18013-ADD-API-04

    > The EUDI Wallet shall provide a global user setting to disable the disclosure of stored EAAs via the mediating API. When this setting is set to disable disclosure, the EUDI Wallet shall not disclose the presence of stored EAAs to the mediating API. Moreover, the EUDI Wallet should subsequently enable the User to select individual attestations to be disclosed to the mediating API.

EUDI Wallet conformance testing applies this reading.

Public entry: [eudi-doc-standards-and-technical-specifications#702](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/702)

## Notes

For errata to ETSI standards:

> This erratum is interim guidance from the EC. It is not an official correction by ETSI and has no legal effect. The authentic text of the standard is the version published by ETSI.

For errata to Commission Implementing Regulations:

> This erratum is interim guidance from the EC. It has no legal effect and does not amend the Implementing Regulation. The authentic text is the one published in the Official Journal of the European Union.
