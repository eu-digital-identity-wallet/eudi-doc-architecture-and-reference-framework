# I - Natural person representing another natural person

Version 0.5, updated 30 November 2026

[Link to GitHub discussion](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/discussions/495)

## 1. Introduction

### 1.1 Discussion Paper topic description

This document is the Discussion Paper for European Digital Identity Cooperation Group regarding
*Topic I - Natural person representing another natural person*.

>**TBD:** This paper focuses only in the case of a natural person representing another
natural person and *not in the case of a natural person representing a legal 
person*.


## 1.2 Key words

This document uses the capitalised key words 'SHALL', 'SHOULD' and 'MAY' as
specified in [[RFC 2119](https://www.rfc-editor.org/info/rfc2119/)], i.e., to indicate requirements, recommendations and
options specified in this document.

In addition, 'must' (non-capitalised) is used to indicate an external
constraint, for instance a self-evident necessity or a requirement that is
mandated by an external document. The word 'can' indicates a capability, whereas
other words, such as 'will' and 'is' or 'are' are intended as statements of
fact.

## 1.3 Document structure

This document is structured as follows:

- Section 2 presents legal requirements related to powers and mandates.
- Section 3 discusses uses cases related to powers and mandates.
- Section 4 outlines possible solutions for powers and mandates.
- Section 5 lists the additions and changes that will be made to the ARF as a result of discussing this topic with the Member States.

## 2. Background 

### 2.1 Legal requirements

#### 2.1.1 Legal requirements for representation of another natural person from Regulation (EU) No. 910/2014

Regulation [[(EU) No 910/2014](http://data.europa.eu/eli/reg/2014/910/oj)], which has been amended by 
Regulation [[(EU) 2024/1183](http://data.europa.eu/eli/reg/2024/1183/oj)] states in its Article 3 (1)

> “electronic identification” means the process of using person identification 
data in electronic form uniquely representing either a natural or legal person, 
or **a natural person representing another natural person** or a legal person

Article 3 (2) defines 

> “electronic identification means” means a material and/or immaterial unit containing person
 identification data and which is used for authentication for an online service or, where appropriate, for an offline service;

Similarly, Article 3 (3) states

> “person identification data” means a set of data that is issued in accordance 
with Union or national law and that enables the establishment of the identity of 
a natural or legal person, or of **a natural person representing another natural person 
or a legal person**.

Additionally, Article 3 (4) states

> “electronic identification scheme” means a system for electronic identification 
under which electronic identification means are issued to natural or legal persons
or **natural persons representing other natural persons** or legal persons

Similarly, Article 3, (5a) states

> “user” means a natural or legal person, or **a natural person representing another natural 
person** or a legal person, that uses trust services or electronic identification means 
provided in accordance with this Regulation.

Additionally, Article 3 (6) defines

> “relying party” means a natural or legal person that relies upon electronic identification, European Digital Identity Wallets or other electronic identification means, or upon a trust service;

Article 5a, 5(f) of the same regulation states:

> ensure that the person identification data, which is available from the electronic 
identification scheme under which the European Digital Identity Wallet is provided, 
uniquely represents the natural person, legal person or **the natural person representing 
the natural** or legal person, and is associated with that European Digital Identity Wallet

Article 12 (4) (d) of the same regulation requires that the interoperability framework shall 
consist of:

> [...] a reference to a minimum set of person identification data necessary to uniquely 
represent a natural or legal person, or a **natural person representing another natural person** 
or a legal person, which is available from electronic identification schemes

Finally, ANNEX VI of the same regulation (MINIMUM LIST OF ATTRIBUTES) states:

> [...] 9. Powers and mandates to represent natural or legal persons


#### 2.1.2 Legal requirements for the EU Power of Attorney introduced in Directive (EU) 2025/25

The Directive [[(EU) 2025/25](http://data.europa.eu/eli/dir/2025/25/oj)] is
also noteworthy here, because it adds an Article 16c (Digital EU power of attorney) to Directive
[[(EU) 2017/1132](http://data.europa.eu/eli/dir/2017/1132/oj)], which seeks to harmonise company law. 

>1.   Member States shall ensure that, in order to carry out procedures within the scope of this Directive in another Member State, in particular the formation of companies, the registration or closure of branches, and cross-border conversions, mergers and divisions, companies listed in Annexes II and IIB can use a template for the digital EU power of attorney in accordance with this Article to authorise a person to represent the company.
>     The digital EU power of attorney shall be drawn up, amended or revoked in accordance with national requirements. Such national requirements for drawing up, amending or revoking the digital EU power of attorney shall at least include the verification by courts, notaries or other competent authorities of the identity, legal capacity and authority to represent the company of the person granting, amending or revoking the power of attorney.
>
>     Member States shall ensure that the digital EU power of attorney is authenticated by means of **trust services** as referred to in Regulation (EU) No 910/2014, and that its granting, amendment or revocation is **compatible for use with the European Digital Identity Wallet** as provided for in Regulation (EU) 2024/1183.
>

>2.   The digital EU power of attorney shall be accepted as evidence of the authorised person’s entitlement to represent the company as specified in the document.

>3.   Member States may require that the digital EU power of attorney, any amendment to it, and any revocation of it, is to be filed with a register. In such a case, the fees charged for obtaining access to the information about the digital EU power of attorney shall not exceed the administrative costs thereof, including the costs of development and maintenance of registers.
  
>4. The Commission shall, by means of implementing acts as referred to Article 24(2), point (e), establish the **template for the digital EU power of attorney**, which shall include at least data fields about the scope of representation, the person authorised to represent the company and the type of representation. The Commission shall publish that template on the portal in all official languages of the Union.

The mentioned implementing act referred to in Article 24 (2) (b) contains the following stipulation:  

>2.   By means of implementing acts, the Commission shall also adopt the following:
>> [...]
>>
>> (e) the technical specifications, including compatibility with the European Digital Identity Wallet as provided for in Regulation (EU) 2024/1183, as well as the taxonomy and the multilingual template for the digital EU power of attorney referred to in Article 16c;
>> the technical specifications and detailed list of data defining the verification referred to in Article 16e(1), point (b).
>> 
>> The Commission shall adopt the implementing acts referred to in the first subparagraph by **31 July 2026**. Those implementing acts shall be adopted in accordance with the examination procedure referred to in Article 164(2).’

>**ToDo:** What is the status of the mentioned implementing act which was scheduled for **31 July 2026**?.

### 2.2 Related Work

Powers and mandates in a cross-border setting have been intensively studied in the 
EU-funded [[SEMPER](https://www.a-sit.at/en/semper/)] project. 
This project in particular developed an ontology for powers and mandates 
[[ISA2-Ont](https://interoperable-europe.ec.europa.eu/collection/isa-action-201612-semantic-interoperability-representation-powers-and-mandates-0/solution/representation-powers-and-mandates-ontology)], 
studied aspects of semantic interoperability [[ISA2-SemInt](https://interoperable-europe.ec.europa.eu/collection/isa-action-201612-semantic-interoperability-representation-powers-and-mandates-0)] and integrated the functionality for powers and mandates
into eIDAS-Nodes according to Article 2 (1) of [[(EU) 2015/1502](http://data.europa.eu/eli/reg_impl/2015/1501/oj)]. This work is 
today also reflected in clause 2.8 of [[eIDAS-SAML-AP](https://ec.europa.eu/digital-building-blocks/sites/download/attachments/467109280/eIDAS%20SAML%20Attribute%20Profile%20v1.4.1_final.pdf?version=1&modificationDate=1729176514404&api=v2)],
which defines representative attributes, which are prefixed with `Representative`. There is also an approved 
sector-specific attribute [`PowerOfRepresentationScope`](https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/716151223/Repository+for+sector+specific+attributes), which is identified
by the URI `http://data.europa.eu/p4s/attributes/PowerOfRepresentationScope`.

>**TBD:** Is there already a set of more or less agreed scopes within the EUMS or even on a 
> European level in a cross-border setting? 

The large scale pilot project [WE BUILD](https://www.webuildconsortium.eu/) has developed a draft
for an Attestation Rulebook for attestations of type EU Power of Attorney [[RB-EU-PoA](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-eu-poa)] and 
a draft for other Power of Attorneys [[RB-EU-PoX](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-poa-pox)]. 

There are existing system for electronic mandates in Finland [e-Authorizations](https://www.suomi.fi/e-authorizations) and 
the [Vollmachtenservice](https://www.bundeskanzleramt.gv.at/agenda/digitalisierung/vollmachtenservice.html) in Austria for example.    
Furthermore the Estonian Prime Minister has recently announced that Estonia is working on a national law for 
the authorization of AI agents [[EE-PM](https://valitsus.ee/en/news/prime-minister-michal-estonia-become-first-country-create-digital-identities-ai-agents)] 
and a corresponding innovation project [[EE-RR/A](https://www.ria.ee/en/state-information-system/artificial-intelligence/reason-reserve-aruait)] has 
been started at the Estonian Information System Authority (RIA). 

>**TBD:** How can the very valuable inputs from Arne and Anton be referenced? Are they available publicly?

## 3 Use Cases for Powers and Mandates

To better understand the subject matter it seems to be worthwhile to recall a few typical use 
cases for powers and mandates. 

### 3.1 Representation of minors 

One common use case is the legal representation of minors or individuals with 
diminished legal capacity. For example parents or legal guardians should be empowered 
to make decisions and act on behalf of their children and represent them when accessing 
educational platforms, healthcare services, government benefits, or other services. 
The EU Digital Identity Wallet should therefore accommodate such delegation in a secure and 
verifiable manner.

### 3.2 Management of affairs for eldery or incapacitated individuals

Another important use case is the management of affairs for elderly or incapacitated 
individuals. In these cases individuals can be assigned as legal representatives to 
manage healthcare, financial, and personal matters. This could translate into a caregiver 
or relative holding a proper delegation to, for instance, access health records or 
submit applications for social care services on behalf of the person they represent.

### 3.3 Power of attorney

Power of attorney is another class of use cases of a natural person (the representative) acting on 
behalf of another natural person (the principal). Here one further differentiate with respect to the 
exact legal setting and distinguish between use cases related to the EU Power of Attorney [[RB-EU-PoA](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-eu-poa)] related 
to company law introduces within [[(EU) 2025/25](http://data.europa.eu/eli/dir/2025/25/oj)] or other power of attorneys 
in other legal settings [[RB-EU-PoX](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-poa-pox)].

### 3.4 Mandates

The legal character of a mandate is slightly different and there are again many different flavours of mandates, which 
appear in practice. A widely used type of mandate is the SEPA-Mandate [[EPC002-09](https://www.europeanpaymentscouncil.eu/document-library/implementation-guidelines/sepa-direct-debit-core-e-mandate-service-0)],
which is used in the corresponding  
[[EPC222-07](https://www.europeanpaymentscouncil.eu/document-library/rulebooks/2025-sepa-direct-debit-business-business-rulebook-version-1-2)] SEPA Direct Debit scheme in which the mandate is issued and signed 
by the debtor and handed over to the relying party, which acts as creditor and withdraws the amount stated in the mandate from the bank account of the debtor.     

### 3.5 Authorized representatives for the European Business Wallet

The Draft [[COM(2025) 838 final](https://eur-lex.europa.eu/legal-content/en/TXT/?uri=COM%3A2025%3A838%3AFIN)] of the
Proposed Regulation on the European Business Wallet includes the following definitions in its Article 3:

> (1) ‘European Business Wallet’ means a digital solution [...] for the following purposes:
> [...] 
> >(c) to enable the creation, management and delegation of mandates to authorised representatives;
> 
> >(18) ‘authorised representative’ means a natural or legal person acting on behalf of the European Business Wallet owner in executing and operating functions of a designated European Business Wallet on the basis of an authorisation granted by a European Business Wallet owner;
> 
> >(19) ‘mandate’ means the authorisation granted by a European Business Wallet owner to an authorised representative,                 enabling that representative to act on behalf of the owner in executing and operating functions of a designated European Business Wallet;
> 
> >(22) ‘user’ means a natural or legal person, or a natural person representing another natural person or a legal person, that                 uses European Business Wallets or European Business Wallet electronic identification means provided in accordance with this Regulation;

**TBD:** Is this part of the scope?

### 3.6 Authorizations for AI-Agents

**TBD:** Is this part of the scope?


## 4 System architectures for handling of powers and mandates

### 4.1 Reference scenarios

#### 4.1.1 Scenario #1 (No Mandate)

The first scenario (Scenario #1, No Mandate) serves as starting point for the following 
discussion and as basic reference. In this scenario the User, which is a natural person, uses some 
electronic identification (eID) means and the related personal identification data (PID) to authenticate at some Relying Party. In this basic scenario there is no mandate involved. 

![Scenario-1-No-Mandate](img/Scenario-1-No-Mandate.svg)

#### 4.1.2 Scenario #2 (Attestation-based Mandate)

In this scenario (Scenario #2, Attestation-based Mandate) there are two Users involved, which both use 
their eID means with their PID. In this scenario the Principal wants to mandate the Representative, which 
is realised by involving a specific trust service, which acts as issuer of a mandate in form of an electronic 
attestation to the eID means of the Representative, which may by an EUDI-Wallet for example. During this 
issuing step the trust service may also communicate with an authentic source to retrieve required data 
or store the mandate in a corresponding registry. After the issuing process of the mandate in form of an electronic attestation, the Representative may then authenticate at 
the Relying Party and present the mandate to make clear, that it is not acting on behalf of its own, but on 
behalf of the Principal.

![Scenario-2-Attestation-based-Mandate](img/Scenario-2-Attestation-based-Mandate.svg)


#### 4.1.2.1 Attestation Issuance

Based on [[(EU) No 910/2014](http://data.europa.eu/eli/reg/2014/910/oj)], it is
possible to issue an attestation to a Representative after a suitable 
authentication and consent step of the Principal in accordance with
applicable national and European legislation. For certain use cases (e.g., parent-child
relationships), the attestation provider should be able to retrieve the relevant
information from authentic sources at the national level or through designated
intermediaries. In other cases (e.g., power of attorney), the represented natural
person may be required to explicitly authorize the representative.

Attestation for a natural person issued to a representative SHALL be managed through 
a distinct attestation type. This attestation type SHALL specify the nature of the 
representation and SHALL clearly define the operations that the representative is 
authorized to perform, thereby restricting the scope of their authority. It SHALL NOT 
be possible to conceal this information.

Furthermore, this attestation type SHALL be either short-lived or revocable. In
the case of revocable attestations, all entities that, according to applicable law,
are entitled to revoke them SHALL have the capability to do so. It is emphasized
that the high-level requirements concerning attestation revocation, as defined in
Annex 2 of the [[ARF](https://eudi.dev/latest/)] and pertinent standards such as
[[ETSI TS 119 471](https://www.etsi.org/deliver/etsi_ts/119400_119499/119471/01.01.01_60/ts_119471v010101p.pdf)] and
[[ETSI TS 119 472-1](https://www.etsi.org/deliver/etsi_ts/119400_119499/11947201/01.02.01_60/ts_11947201v010201p.pdf)] 
also apply to this attestation type.

#### 4.1.2.2 Attestation Presentation

A natural person should be able to represent another natural person when interacting
with a Relying Party. The Relying Party SHALL always be made aware that it is
interacting with a legal representative or agent. This is ensured by the fact that
the corresponding Wallet Unit presents an attestation of a distinct type, which makes it 
clear that the Representative is not acting on its own behalf, but on behalf of the Principal. 

#### 4.1.2.3 Discussion Points for Attestation-based Mandates

**TBD:** Which policy-constraints should be carried over from clause 4 of [RFC 5280](https://www.rfc-editor.org/info/rfc5280/#section-4) to the case of 
attestation-based mandates? In particular, do we need analogues of  

* [4.2.1.4. Certificate Policies](https://www.rfc-editor.org/info/rfc5280/#section-4.2.1.4)
* [4.2.1.5. Policy Mappings](https://www.rfc-editor.org/info/rfc5280/#section-4.2.1.5)
* [4.2.1.10. Name Constraints](https://www.rfc-editor.org/info/rfc5280/#section-4.2.1.10)
* [4.2.1.11. Policy Constraints](https://www.rfc-editor.org/info/rfc5280/#section-4.2.1.11)
* [4.2.1.12. Extended Key Usage](https://www.rfc-editor.org/info/rfc5280/#section-4.2.1.12)
* [4.2.1.14. Inhibit anyPolicy](https://www.rfc-editor.org/info/rfc5280/#section-4.2.1.14)

**TBD:** Do we need a specific validation policy for attestation-based mandates?

**TBD:** What is the exact relationship to embedded disclosure policies?  

**TBD:** How would a user-centric wallet-to-wallet-flow for issuing a mandate in a proximity 
scenario take place?

#### 4.1.3 Scenario #3 (Signature-based Mandate)

In this scenario (Scenario #3, Signature-based Mandate) there is only the Principal involved and the 
issuing of the mandate simply consists of signing the mandate using a suitable trust service, which is 
then presented to some Relying Party, which is validating the signature. The signed mandate could have a 
human readible or machine readible form, as in [[EPC002-09](https://www.europeanpaymentscouncil.eu/document-library/implementation-guidelines/sepa-direct-debit-core-e-mandate-service-0)] 
for example. The generation of the signature may be performed locally or use remote signature protocols according to
[[ETSI TS 119 432](https://www.etsi.org/deliver/etsi_ts/119400_119499/119432/01.03.01_60/ts_119432v010301p.pdf)].

![Scenario-3-Signature-based-Mandate](img/Scenario-3-Signature-based-Mandate.svg)


#### 4.1.2.3 Discussion Points for Signature-based Mandates

**TBD:** Which of the existing content committment mechanisms in [[ETSI TS 119 152-1](https://www.etsi.org/deliver/etsi_ts/119100_119199/11915201/01.01.01_60/ts_11915201v010101p.pdf)] or [[ETSI TS 119 182-1](https://www.etsi.org/deliver/etsi_ts/119100_119199/11918201/01.02.01_60/ts_11918201v010201p.pdf)] 
need to be applied or would be helpful for signature-based mandates?  

## 4 Additions and changes to the ARF

> **IMPORTANT NOTE:** The set of HLRs and possible changes to the ARF should be discussed and derived **after finalising the scope** of the present document. 

### 4.1 High-Level Requirements to be added to Annex 2
**Requirement 1**
The Commission SHALL create a Rulebook for attestations issued to a natural
person representing another natural person. The Rulebook SHALL include attributes
used for defining a validity period, the nature of the representation, and the operations 
the representative is authorized to perform, thereby limiting the scope of its authorization.

**Requirement 2**
An Attestation Provider issuing attestations to a natural
person representing another natural person  SHALL ensure 
that either the attestations are short-lived or that all entities which, according 
to applicable law, must have the ability to revoke such attestations are able to do so. 

### 4.2 High-Level Requirements to be changed

### 4.3 Descriptions to be added to the ARF main document

## 5 References

| Identifier                                                                                                                                                                                                | Reference                                                                                                                                                                                                                                                                                                                                     | 
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| 
| [[COM(2025) 838 final](https://eur-lex.europa.eu/legal-content/en/TXT/?uri=COM%3A2025%3A838%3AFIN)] | European Commission: *Proposal for a REGULATION OF THE EUROPEAN PARLIAMENT AND OF THE COUNCIL on the establishment of European Business Wallets*, 19 November 2025 |                                                                                                                                                                                                                                                                                                                                                 | 
| [[(EU) No 910/2014](http://data.europa.eu/eli/reg/2014/910/oj)]                                                                                                                                           | *Regulation (EU) No 910/2014 of the European Parliament and of the Council of 23 July 2014 on electronic identification and trust services for electronic transactions in the internal market and repealing Directive 1999/93/EC*                                                                                                             |
| [[(EU) 2015/1502](http://data.europa.eu/eli/reg_impl/2015/1501/oj)]                                                                                                                                       | *Commission Implementing Regulation (EU) 2015/1501 of 8 September 2015 on the interoperability framework pursuant to Article 12(8) of Regulation (EU) No 910/2014 of the European Parliament and of the Council on electronic identification and trust services for electronic transactions in the internal market (Text with EEA relevance)* |
| [[(EU) 2017/1132](http://data.europa.eu/eli/dir/2017/1132/oj)]                                                                                                                                            | *Directive (EU) 2017/1132 of the European Parliament and of the Council of 14 June 2017 relating to certain aspects of company law (codification) (Text with EEA relevance.)*                                                                                                                                                                 | 
| [[(EU) 2024/1183](http://data.europa.eu/eli/reg/2024/1183/oj)]                                                                                                                                            | *Regulation (EU) 2024/1183 of the European Parliament and of the Council of 11 April 2024 amending Regulation (EU) No 910/2014 as regards establishing the European Digital Identity Framework*                                                                                                                                               |
| [[(EU) 2025/25](http://data.europa.eu/eli/dir/2025/25/oj)]                                                                                                                                                | *Directive (EU) 2025/25 of the European Parliament and of the Council of 19 December 2024 amending Directives 2009/102/EC and (EU) 2017/1132 as regards further expanding and upgrading the use of digital tools and processes in company law (Text with EEA relevance)*                                                                      |                                                                     |
| [[ARF](https://eudi.dev/latest/)]                                                                                                                                                                         | European Commission: *Architecture and Reference Framework for the EU Digital Identity Wallet*, Version 3.0.0, 21 July 2026                                                                                                                                                                                                                   |
| [[EE-PM](https://valitsus.ee/en/news/prime-minister-michal-estonia-become-first-country-create-digital-identities-ai-agents)]                                                                             | Republic of Estonia Government: *Prime Minister Michal: Estonia to become first country to create digital identities for AI agents*,  17 June 2026                                                                                                                                                                                            |  
| [[EE-RR/A](https://www.ria.ee/en/state-information-system/artificial-intelligence/reason-reserve-aruait)]                                                                                                 | RIA: *Reason Reserve / Aruait*, an innovation project of the Estonian Information System Authority (RIA), 2026                                                                                                                                                                                                                                
| [[EPC002-09](https://www.europeanpaymentscouncil.eu/document-library/implementation-guidelines/sepa-direct-debit-core-e-mandate-service-0)]                                                               | European Payment Council: *SEPA Direct Debit Core E-Mandate Service Implementation Guidelines 2023*, version 1.1, 14 November 2023                                                                                                                                                                                                            | 
| [[EPC222-07](https://www.europeanpaymentscouncil.eu/document-library/rulebooks/2025-sepa-direct-debit-business-business-rulebook-version-1-2)]                                                            | European Payment Council: *SEPA Direct Debit Business-To-Business Scheme Rulebook*, 2025 version 1.2                                                                                                                                                                                                                                          |
| [[eIDAS-SAML-AP](https://ec.europa.eu/digital-building-blocks/sites/download/attachments/467109280/eIDAS%20SAML%20Attribute%20Profile%20v1.4.1_final.pdf?version=1&modificationDate=1729176514404&api=v2)] | eIDAS Cooperation Group: *eIDAS SAML Attribute Profile*, Version 1.4.1, 09 September 2024                                                                                                                                                                                                                                                     |
| [[ETSI EN 319 471](https://tinyurl.com/WI-319471)]                                                                                                                                                        | ETSI EN 319 471: *Electronic Signatures and Trust Infrastructures (ESI); Policy and Security requirements for Providers of Electronic Attestation of Attributes Services*, V1.1.8 (2026-11)                                                                                                                                                   |
| [[ETSI TS 119 152-1](https://www.etsi.org/deliver/etsi_ts/119100_119199/11915201/01.01.01_60/ts_11915201v010101p.pdf)                                                                                     | ETSI TS 119 152-1: *Electronic Signatures and Trust Infrastructures (ESI); CB AdES (CBOR-AdES) digital signatures; Part 1: Building blocks and CB-AdES baseline signatures*, V1.1.1 (2026-03) |
| [[ETSI TS 119 182-1](https://www.etsi.org/deliver/etsi_ts/119100_119199/11918201/01.02.01_60/ts_11918201v010201p.pdf)]                                                                                    | ETSI TS 119 182-1: *Electronic Signatures and Trust Infrastructures (ESI); JAdES digital signatures; Part 1: Building blocks and JAdES baseline signatures*,  V1.2.1 (2024-07)  |
| [[ETSI TS 119 432](https://www.etsi.org/deliver/etsi_ts/119400_119499/119432/01.03.01_60/ts_119432v010301p.pdf)]                                                                                          | ETSI TS 119 432: *Electronic Signatures and Trust Infrastructures (ESI); Protocols for remote digital signature creation*,  V1.3.1 (2026-03)                                                                                                                                                                                                  | 
| [[ETSI TS 119 471](https://www.etsi.org/deliver/etsi_ts/119400_119499/119471/01.01.01_60/ts_119471v010101p.pdf)]                                                                                          | ETSI TS 119 471: *Electronic Signatures and Trust Infrastructures (ESI); Policy and Security requirements for Providers of Electronic Attestation of Attributes Services*, V1.1.1 (2025-05)                                                                                                                                                   |
| [[ETSI TS 119 472-1](https://www.etsi.org/deliver/etsi_ts/119400_119499/11947201/01.02.01_60/ts_11947201v010201p.pdf)]                                                                                    | ETSI TS 119 472-1: *Electronic Signatures and Trust Infrastructures (ESI); Profiles for Electronic Attestation of Attributes; Part 1: General requirements*, V1.2.1 (2026-02)                                                                                                                                                                 |
| [[ETSI TS 119 472-2](https://www.etsi.org/deliver/etsi_ts/119400_119499/11947202/01.03.01_60/ts_11947202v010301p.pdf)]                                                                                    | ETSI TS 119 472-2: *Electronic Signatures and Trust Infrastructures (ESI); Profiles for Electronic Attestation of Attributes; Part 2: Profiles for EAA/PID Presentations to Relying Party*, V1.3.1 (2026-07)                                                                                                                                  |
| [[ETSI TS 119 472-3](https://www.etsi.org/deliver/etsi_ts/119400_119499/11947203/01.01.01_60/ts_11947203v010101p.pdf)]                                                                                    | ETSI TS 119 472-3: *Electronic Signatures and Trust Infrastructures (ESI); Profiles for Electronic Attestation of Attributes; Part 3: Profiles for issuance of EAA or PID*, V1.1.1 (2026-03)                                                                                                                                                  |
| [[ISA2-SemInt](https://interoperable-europe.ec.europa.eu/collection/isa-action-201612-semantic-interoperability-representation-powers-and-mandates-0)]                                                    | European Commission: *Semantic interoperability for representation powers and mandates (bis)*, ISA Action 2016.12, 2016                                                                                                                                                                                                                       | 
| [[ISA2-Ont](https://interoperable-europe.ec.europa.eu/collection/isa-action-201612-semantic-interoperability-representation-powers-and-mandates-0/solution/representation-powers-and-mandates-ontology)]  | European Commission: *Representation of Powers and Mandates Ontology*, developed within ISA Action 2016.12, 2016                                                                                                                                                                                                                              |
| [[ISO 3166-1](https://www.iso.org/standard/72482.html)]                                                                                                                                                   | ISO 3166-1:2020. *Codes for the representation of names of countries and their subdivisions*                                                                                                                                                                                                                                                  |  
| [[RB-EU-PoA](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-eu-poa)]                                                                                  | WE BUILD: *Attestation Rulebook for attestations of type EU Power of Attorney (EU PoA)*, Version 0.2, 05 October 2026                                                                                                                                                                                                                         |
| [[RB-EU-PoX](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-poa-pox)]                                                                                 | WE BUILD: *Attestation Rulebook for attestations of type Power of Attorney*, Version 1.2, 06 November 2026                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                   |                                                                                                                                                                                                                                                                  | WE BUILD: *Attestation Rulebook for attestations of type EU Power of Attorney (EU PoA)*, Version 0.2, 05 October 2026 |
| [[RFC 2119](https://www.rfc-editor.org/info/rfc2119/)]                                                                                                                                                    | S. Bradner: *BCP 14: Key words for use in RFCs to Indicate Requirement Levels*, RFC 2119, March 1997                                                                                                                                                                                                                                          |
| [[RFC 8174](https://www.rfc-editor.org/info/rfc8174/)]                                                                                                                                                    | B. Leiba: *BCP 14: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words*, RFC 8174, May 2017                                                                                                                                                                                                                                             | 
| [[SD-JWT VC](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/)]                                                                                                                               | O. Terbu, D. Fett, B. Campbell: *SD-JWT-based Verifiable Digital Credentials (SD-JWT VC)*, IETF Internet Draft, 2026                                                                                                                                                                                                                          |
| [[SEMPER](https://www.a-sit.at/en/semper/)]                                                                                                                                                               | SEMPER Consortium: *Cross-border Semantic Interoperability of Powers and Mandates*, Summary of CEF-Project *SEMPER* (INEA/CEF/ICT/A2018/1633489), December 2020                                                                                                                                                                               | 
