---
name: fr-gdpr-unsolicited-marketing
description: Handle unsolicited commercial contacts in France (cold calls, SMS, emails) under the GDPR and French law. Identify the caller or sender, verify the company against official registers, find the privacy or DPO contact, write a GDPR rights request (Art. 14, 15, 17, 21), never use tracking links or pixels, analyse unsubscribe-link wording, qualify mass mailings, and file SignalConso reports and CNIL complaints. Load for any unsolicited marketing message, cold call about energy renovation, GDPR rights request, DPO search, or CNIL complaint preparation.
license: CC BY-ND 4.0 with additional restrictions (Skill Protection License, see LICENSE in this directory)
metadata:
  author: mdeweerd
  version: "1.9"
  domain: compliance
  complexity: advanced
  language: English
  tags: gdpr, rgpd, france, unsolicited-email, telemarketing, signalconso, cnil, dpo, tracking-pixels
---

# Handle unsolicited marketing under French law: identification, GDPR rights request, complaints

French law applies (RGPD, loi Informatique et Libertés, code des postes et des communications électroniques, code de la consommation). The French legal terminology is authoritative, and the templates aimed at French recipients or French authorities are written in French on purpose: send them as they are. This skill prepares a cessation-of-contact request, a GDPR rights request, SignalConso reports and CNIL complaints after an unsolicited commercial call or email, with reasoned identification of the caller or sender, diligent verification of the company, privacy-contact research and anonymisation of the message body.

## When to Use

- An unsolicited commercial call, SMS or email was received, on any subject (energy renovation, insurance, banking, SaaS, B2B services)
- An email address used as a legitimate identifier for one service receives prospecting from an unrelated company
- A GDPR rights request must be written (access, erasure, objection, information on the source of data)
- The DPO or privacy contact of a company must be found before sending a request
- A follow-up is due: response deadline reached, reminder to send, bounce on an incomplete or evasive reply, or the request's promised date arrived
- A SignalConso report or a CNIL complaint must be prepared

## Inputs

- Caller number (often a geographic or VoIP fixed line, not identifiable in reverse directories), name heard on the phone (possibly deformed or barely audible), sales pitch, announced location (never reliable).
- Unsolicited email: subject, sender, legal footer (company, postal address, unsubscribe link). Preserve the original message (.eml or .msg if possible; and PDF printout as weaker fallback, never a forwarded copy or a screenshot) and explain methods to the non-technical requester if needed.
- Reused email address: the target address is a legitimate identifier with one provider and receives prospecting from an unrelated company: two distinct recipients, two distinct messages (Model E to the provider, Model D to the sender).

## Legal framework (re-verify at each use)

French texts change: re-verify every cited article on Légifrance (legifrance.gouv.fr) at each use, and cite the article with its Légifrance link in any written request.

- Art. L. 223-1 code de la consommation: total ban on telephone prospecting for energy-renovation work, including a purported audit or "eligibility check".
- Since 11 August 2026: every commercial call, on any subject, requires an explicit, prior and traceable consent; the burden of proof is on the professional. Bloctel is deactivated; reports are filed on SignalConso.
- GDPR: Art. 21 (objection to direct marketing, absolute and unconditioned under 21(3)), Art. 17 (erasure), Art. 14 (information when data was not collected from the person), Art. 12 (one-month response deadline), Art. 77 (complaint to the supervisory authority). The loi Informatique et Libertés governs the constitution of prospecting files.
- Art. L. 34-5 CPCE: prior consent (opt-in) required for email prospecting to natural persons; the existing-customer exception ("similar products or services") is narrow. An unsolicited sending contradicts even the privacy policies that promise not to send any.
- Art. 82 of law n° 78-17 (trackers in terminal equipment): see the "Tracking pixels" section.
- US company certified under the EU-U.S. Data Privacy Framework: independent recourse via dataprivacyframework.gov, plus a CNIL complaint for an EU resident.

## Research method: identify the caller

Proceed in this order and record, at each step, the date and the sources:

1. Number: reverse directories and crowd-sourced spam lists. Frequently unidentified: call centres change numbers for each campaign.
2. Name heard: exact web search in quotes, then every phonetic or spelling variant (full name, pronounced acronym, and so on). Look for matching commercial sites and victim reports.
3. Website found: open the home page AND the legal pages (`/mentions-legales`, `/mentions-legale`, `/legal`, `.php` depending on the CMS); extract publisher, SIREN/SIRET, RCS, head office, NAF code, host, contact email.
4. Cross-check the SIREN on at least two registries (for example pappers.fr, societe.com, annuaire-entreprises.data.gouv.fr). Verify active status, dates, officer, trade names, recent legal notices.
5. If the first name fails: widen to similarly named companies in the same sector, and verify each lead with the same diligence.
6. Rank the candidates by plausibility. Never assert a number-to-company match without proof: state the confidence level and the analysis performed.

## Diligent company verification (mandatory before any report)

- Status on the day of the report: company active in the national register and the RCS. A deregistered company has no valid recipient: exclude it and document the dates, because a call after deregistration points to another entity.
- Double control on two independent registries.
- Trade names and acronyms: verify the registered name AND the trade name or acronym, plus recent legal notices (acronym abandonment, renaming before deregistration).
- Website still online and functional: open the home page; a placeholder ("Site will be available soon") signals an inactive storefront. Date the verification.
- Coherence between the declared activity (NAF) and the sales pitch: an unrelated activity degrades the candidate ranking.
- Record for each candidate: SIREN, SIRET of the head office, status and key dates, head office, officer, trade names, verified URLs.

## Identify the sender of an unsolicited email

1. Legal footer of the email: sending company, postal address, unsubscribe link. A footer claiming a subscription is an allegation of the sender, not a proof: keep the original timestamped email.
2. Verify the company on its own site: privacy policy (GDPR address, any named DPO), terms, contact page. URLs vary (`/terms` and `/terms-of-service`, `/privacy` and `/privacy-policy`): try several before concluding an address is not published.
3. Cross-check the legal entity and its ownership: a brand may have changed hands; the controller today is not necessarily the entity that originally built the contact list.
4. The domain of the target address (for example a SaaS identifier reused) does NOT orient the identification of the sender: if the address was shared or leaked, any sender is possible.

## Unsubscribe links: never use them on an unsolicited sending

Do not click the unsubscribe links of an unsolicited prospecting email; use the formal GDPR request (Model C or D) instead. Reasons:

1. No opposable proof: the click generally leaves no timestamped trace of the refusal nor any written confirmation; the GDPR request sets the start of the Art. 12(3) one-month deadline and calls for a written confirmation of the actions taken.
2. Unknown and often partial scope: the link frequently unsubscribes on the routing tool, sometimes only on the single list, without removing the address from the files of the client (mandant) nor from its sources; an Art. 21 objection cannot be bounded by the sender to one list.
3. Data source not covered: unsubscribing says nothing about the origin of the address (Art. 14 GDPR), an information that is due; only the formal request obtains it.
4. The click confirms the address is active (individual tracking tokens, opening pixel) and can be logged as an engagement, marking the address as "warm" for a new campaign.

Rule: the unsubscribe link is only appropriate for a subscription consented to voluntarily. For an unsolicited sending (without registration or consent), the formal GDPR route applies: Art. 21 objection covering every campaign and every mandant, Art. 17 erasure, Art. 14/15 source, Art. 12 written confirmation.

Missing unsubscribe link: if the message carries none, state this absence explicitly in the GDPR request. The request is addressed to the sender but will also be read by the CNIL in case of a complaint: the observation shows the sending bypasses even the only withdrawal mechanism that mass-mailing practice admits.

Dubious unsubscribe-link wording: no wording is prescribed by law, but the link must satisfy Art. L. 34-5 CPCE (valid contact details allowing a cessation request, at no cost other than the transmission cost; objection offered "expressly and unambiguously", "free of charge", "in a simple manner" with each sending for the existing-customer exception) and GDPR Art. 21(4) (objection explicitly brought to the attention, presented clearly and separately). Defects to record in the case file (usable in a CNIL complaint), for example a link labelled "Stop receiving emails from me" ("Ne plus recevoir d'emails de ma part."): objection bounded to the personal sender ("from me") while cessation covers the sender, the company acting for it and every mandant, and the GDPR objection covers the controller's processing; unqualified scope ("emails" instead of "marketing or prospecting emails"); hardly readable presentation (small font, light grey, buried in the footer); link relayed through a tracking domain with an individual token (the click then falls under Art. 82 of law n° 78-17). Conduct: do not click; no corrective action is required once the formal objection has been expressed in writing in the GDPR request.

Mass-mailing qualification: an email carrying an opening pixel and links relayed by a tracking domain with individual tokens, addressed without any prior relationship, can be qualified in the request as a mass mailing, citing these objective indicators.

## Tracking pixels in emails: the tracker regime (Art. 82, loi Informatique et Libertés)

Re-verify at each use (references and dates below verified on 07/12/2026).

Verification (in the received email, from the raw .eml source):

1. Observe the opening pixel: a very small remote image (often 1x1, png/jpg/gif) loaded from a domain of the sender or of its routing tool, whose URL carries a recipient identifier. Never display images on reading: extract the URL from the source HTML to avoid triggering the pixel.
2. Observe the tracking links: body links relayed through a tracking domain, with an individual token per recipient.
3. Date the sending against 14/07/2026 (transitional deadline below) and check the absence of consent and of any prior information email.

References:

- Art. 82 of law n° 78-17 of 6 January 1978, single version in force since 01/06/2019 (LEGIARTI000037813978): https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000037813978
- CNIL deliberation n° 2026-042 of 12 March 2026 adopting the recommendation on tracking pixels in emails: https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000053876850
- Final recommendation published 14/04/2026 (CNIL page and PDF): https://www.cnil.fr/fr/recommandation-pixel-suivi-courriels
- CNIL FAQ published 22/07/2026: https://www.cnil.fr/fr/faq-recommandation-pixels-courriers-electroniques

Regime summary:

- Loading a pixel (and following a tracking link) is an access to or inscription of information in the recipient's terminal equipment: prior consent required (Art. 82), except narrow exemptions: exclusive purpose of enabling or facilitating electronic communication, or strict necessity for an online service expressly requested by the user.
- A prospecting email is not a "service expressly requested": the CNIL FAQ states that a prospecting email sent under the "similar products" exception of Art. L. 34-5 CPCE cannot be considered a service requested by the user.
- Independence of regimes: the lawfulness of the sending (Art. L. 34-5 CPCE) does not extend to the tracker; the pixel and the tracking links require their own consent.
- Deliverability and audience measurement: exemptions are strictly framed, inapplicable to the individual tracking of opens and clicks in prospecting (individual tokens, data beyond the strict minimum).
- Transitional approach: for addresses collected before the publication (14/04/2026), the CNIL only required clearly informing recipients of the use of pixels and letting them object, within three months, at the latest 14/07/2026. Past that date, the full rules apply (consent required).

Use in the GDPR request: if the sending (after 14/07/2026) carries a pixel or tracking links with neither consent nor a prior information email, cite Art. 82 of the loi Informatique et Libertés as an autonomous breach, in addition to the GDPR and the CPCE, with CNIL recommendation 2026-042. The pixel and the individual tokens are also the objective indicators of the mass-mailing qualification.

## Writing: think of the third-party readers

The GDPR request does not only target the sender: in case of dispute it is filed and read by non-participating third parties, the CNIL in case of a complaint (Art. 77), the consumer authority, a judge. Write every message as a case exhibit: dated and verified facts, exact legal references with links, neutral tone, no unverifiable assertion, no polemic.

Do not offer the sender an exit door: the disclaimer-invitation clause ("if you contest being the originator of this sending, say so...") is omitted when the observations weigh heavily against a contestation: sending domain controlled by the recipient company, DKIM/SPF/DMARC pass, identity cross-checked with the registries. That clause only makes sense when the attribution is genuinely uncertain (plausible spoofing, hijacked brand, deregistered company). When it is omitted, note it in the sending notes of the case file.

Responsibility of the requester: the request is sent in the requester's name and they remain responsible for its content. Remind them before sending, and do not send on their behalf without their review. They must verify that every piece of information in the request is correct (dates, facts, sender and recipients, cited articles and their links) and that the content is limited to the strict necessary: the facts supporting the rights exercised and nothing more, no irrelevant personal detail, no assertion they cannot stand behind. This limit applies to the facts disclosed, not to the rights exercised (the request stays complete by default). A factual error in a request later filed with a supervisory authority or a court weakens the whole case and engages the requester's credibility, not the drafting tool's.

## DPO: CNIL open-data directory and privacy-contact search

The CNIL publishes the list of organisations having designated a DPO as open data (monthly update):

- Web directory: https://annuaire.dpo-partage.fr (search by SIREN, the most reliable, by organisation name or by area).
- Dataset: https://www.data.gouv.fr/fr/datasets/organismes-ayant-designe-un-e-delegue-e-a-la-protection-des-donnees-dpd-dpo/
- Tabular API (beta): base `https://tabular-api.data.gouv.fr/api`, resource `c5d02b42-1008-4406-83f5-3a81c8b936a3` (opencnil-organismes-avec-dpo.csv). Endpoints: `/profile/`, `/swagger/`, `/data/` (paginated JSON), `/data/csv/`.
- Filters verified 30/10/2026: `<column>__contains=<value>` and `__exact` with percent-encoded column names; other documented operators: `__differs`, `__isnull`, `__isnotnull`, `__notcontains`, and `or(...)` to combine filters.
- Search both name columns: designating organisation AND designated organisation (an outsourced DPO firm covering several organisations).
- Interpretation: presence gives the public DPO contact details as declared to the CNIL (they can be a generic address); absence means no registered designation (lawful outside mandatory cases), the privacy contact is then sought on the company's site.

Finding the privacy contact on the company's site (verify before any sending):

- Privacy policy first: the dedicated address (privacy@, dpo@) is designated there; some name the DPO.
- Terms and legal pages next; a DMCA address is NOT a GDPR channel.
- A single public address may exist: use it rather than the commercial contact.
- If no DPO is identifiable despite massive prospecting: note it, address the request to the generic contact and explicitly ask for forwarding to the DPO.
- A GDPR request needs no justification for the objection to prospecting (Art. 21(3)); erasure under Art. 17 requires the motives (data obtained without lawful basis: mention the unlawful prospecting).
- Archive the web page that designates the contact: if the privacy contact comes from a site, archive (full-page capture with a dated, signed trace, for example SingleFile) the exact page designating it: privacy policy, data-protection page, legal notices, not the home page alone. File the dated capture in the case folder and record it in the case log. The page can change or disappear after the sending: the archive proves the contact verified on the day the request was drafted.
- Archive also the pages that justify the choice of the recipient of the request (legal notices identifying the publisher, the personal-data page designating the rights channel): a later complaint must prove to whom the request was addressed and why that recipient.
- Quote in the request the relevant verbatim excerpts of those pages (statement about data sharing with partners, commitment not to prospect without the recipient's consent, clause on the origin of the contact data): quoted in quotation marks, with the page URL and the archive date. The request then rests on the recipient's own dated writings.

## Anonymisation and minimisation

- Body of the report: no identity data (name, address, situation, income). The company's compliance does not depend on the identity of the contacted person; say so in the message.
- Minimisation: do not confirm to the prospector that the number or address is active beyond the necessary, never give housing or tax data.
- SignalConso asks for a follow-up email: it is used for the processing, it is not commercial contact data; mention this in the message if needed.
- If the message must later be published or shared: redact it first (IPs, tokens, personal identifiers, tracking URLs).

## Case follow-up folder

Open a case folder as soon as the sender is identified, before sending the request, and maintain it until closure (satisfactory reply, complaint filed, or dismissal). It is the future CNIL-complaint file: every element is kept in dated, opposable form, ready to become an annex of the complaint (see `references/cnil-complaint.md`).

Content:

- the original unsolicited email, full raw source (.eml or .msg if possible; and PDF), never reformatted;
- identification and verification of the sender: registries consulted, SIREN, status, verification dates, attribution confidence level;
- full-page archives of the useful pages: the page designating the privacy contact, legal notices, personal-data page (see the DPO section);
- the sent request: final text, recipients, sending date, sending and delivery receipts, a copy of the message as sent;
- replies received, reminders sent, the full correspondence;
- a chronological log (for example a REGISTRE.md): date, action, outcome, document reference; record the archives (URL, date, page archived) and the deadlines in it.

At the deadline, the folder allows an immediate decision: complete reply (closure), incomplete or evasive reply (bounce, see the dedicated section), or silence (reminder and/or complaint, see "Follow-up: deadlines and reminders").

## Support files

- `references/signalconso.md`: SignalConso link inventory — the 19 categories with direct filing links, thematic pages (telemarketing, heat pump, energy grants, photovoltaics, CPF), general pages and the telemarketing routing rules; verified 2026-11-28. Re-scan only if the site structure changes, not for each report.
- `references/cnil-complaint.md`: CNIL complaint procedure — language rule, teleservice access, form steps, attachment constraints, structure of the « objet / situation rencontrée » text, full complaint PDF structure, follow-up after filing.

## Model A: SignalConso report, identified company (French template)

```text
Le [date], j'ai reçu un appel du [numéro]. L'appelant s'est présenté comme [nom entendu, variante(s)],
se prétendant basé à [localisation annoncée], et m'a proposé [discours]. Précision : l'interlocuteur
n'était pas parfaitement compréhensible, et le nom entendu peut correspondre à [variante 1] comme à
[variante 2]. Je n'ai jamais sollicité cet appel ni transmis mes coordonnées.

Voici l'analyse qui me conduit à vous identifier : [chaîne nom entendu → site → éditeur/SIREN →
mentions légales → objet du site → correspondance avec le discours]. J'ai écarté [autre candidat],
car [raison vérifiée, ex. radiée le ... au RNE, antérieurement à l'appel].

Je ne donnerai pas de précisions sur mon identité : elles ne sont d'aucune utilité pour le
traitement de ma demande. Il suffit de respecter la loi, indépendamment de la personne contactée :
ne pas constituer ni exploiter de listes de prospects sans accord préalable et traçable des
personnes concernées. L'article L. 223-1 du code de la consommation (loi du 24 juillet 2020)
interdit tout démarchage téléphonique pour les travaux d'économie d'énergie ; depuis le 11 août
2026, tout appel commercial suppose un consentement explicite, préalable et traçable, dont la preuve
est à votre charge ; la constitution de fichiers de prospection est par ailleurs encadrée par la
loi Informatique et Libertés et le RGPD.

Je vous demande : de cesser immédiatement tout appel, SMS ou courriel à mon égard ; de me radier de
vos fichiers de prospection ; de supprimer mes données personnelles conformément au RGPD ; et de
m'indiquer l'origine des coordonnées utilisées. En cas de nouvel appel, je saisirai la DGCCRF avec
tous éléments utiles.
```

## Model B: SignalConso report, unidentified professional (French template)

```text
Le [date], j'ai reçu un appel non sollicité du [numéro]. Discours : [nom annoncé, discours, offre].
Je n'ai pas pu identifier l'entreprise appelante : [annuaires inversés sans résultat / nom non
retrouvé]. Je n'ai jamais sollicité cet appel ni transmis mes coordonnées.

Je demande la cessation de tout contact et la suppression de mes données, et je signale cet appel
pour documentation de la campagne : l'article L. 223-1 du code de la consommation interdit le
démarchage téléphonique pour les travaux d'économie d'énergie, et depuis le 11 août 2026 tout appel
commercial suppose un consentement explicite, préalable et traçable à la charge du professionnel.
Numéros signalés dans la même campagne : [liste si connue].
```

## Model C: direct GDPR request to the DPO (French template)

Objet : Opposition à la prospection (art. 21 RGPD) et demande d'effacement (art. 17 RGPD)

```text
Madame, Monsieur,

Le [date], j'ai été contacté(e) au [numéro cible] par vos services ou pour votre compte, sans que
j'aie donné de consentement préalable à un appel commercial. Le démarchage téléphonique pour les
travaux d'économie d'énergie est interdit (art. L. 223-1 du code de la consommation), et tout appel
commercial suppose depuis le 11 août 2026 un consentement explicite, préalable et traçable.

Conformément à l'article 21 du RGPD, je m'oppose au traitement de mes données à des fins de
prospection. Conformément à l'article 17 du RGPD, je demande l'effacement de l'ensemble de mes
données personnelles détenues par vos soins ou vos sous-traitants, obtenues sans base légale
valable au regard du démarchage illicite précité.

Je demande également : l'indication de l'origine de mes coordonnées ; la confirmation écrite des
actions réalisées dans le délai d'un mois prévu à l'article 12 du RGPD ; la transmission de cette
demande à votre DPO.

Sans réponse satisfaisante dans ce délai, je saisirai la CNIL et la DGCCRF.
```

## Model D: unsolicited email, formal GDPR request to the sender

Recipient: the verified privacy@ address (or equivalent) of the sender's site, never a DMCA or commercial address. Date the message on the day of sending. If the sender's site carries a relevant statement about the origin of the data or their sharing with partners, quote it verbatim in the request, in quotation marks, with the page URL and the archive date (see the DPO section): the request then rests on the recipient's own dated writings.

Language rule: write the request, at minimum, in an official language of the data subject's country — that version is the authoritative text of the request; preferably use the data subject's preferred language, or the language in which they express themselves best. When the recipient operates in another language, prepend a complete translation into the recipient's language for its convenience, with a statement in both languages that the authoritative version prevails; in case of divergence, that version prevails. For a data subject resident in France the base language is French: the template below is the French base text, and a translation is added for a foreign sender. For a sender operating in the base language, send the base text only.

Completeness rule: the request is COMPLETE by default — it exercises every right concerned by the sending (Art. 14/15 source, Art. 21 objection, Art. 17 erasure, Art. 7 proof of consent, Art. 12(3)-(4) confirmation, forwarding to the DPO). Only the user decides to slim the request down; never reduce it in advance in the name of minimisation. The request for the source (Art. 14/15) is systematic and comes first in the list, whatever the language of the message; it carries no justification in the message: the origin of the data is never certain for the data subject, even if they may have communicated the address themselves (an upstream sharing, leak or resale remains possible), and demonstrating the origin rests on the controller.

Objet : Demande RGPD officielle — courriel commercial non sollicité envoyé à mon adresse
(foreign sender: prefix with "Official GDPR request — unsolicited commercial email sent to my address")

```text
Madame, Monsieur,

Le [date], j'ai reçu de [société] un courriel commercial non sollicité à l'adresse [adresse]. Ce
courriel vantait [objet]. [Le cas échéant : Il invoque un abonnement que je n'ai jamais créé.]

La présente est une demande officielle au sens du Règlement général sur la protection des
données (RGPD).

Je n'ai jamais souscrit à aucun service de [société], jamais créé de compte, et jamais consenti
à recevoir de communications commerciales ou promotionnelles de votre part. Je m'oppose au
titre de l'article 21 du RGPD au traitement de mes données personnelles à des fins de
prospection commerciale, et je vous demande :

1. de m'indiquer la source par laquelle vous avez obtenu cette adresse, avec l'identification
   complète de cette source (identité et coordonnées du ou des tiers concernés, date et
   circonstances de l'obtention), et si l'adresse a été collectée, achetée, louée ou transmise
   par un tiers (art. 14 et 15 RGPD) ;
2. de cesser immédiatement et définitivement tout traitement de mes données personnelles à des
   fins de prospection, et de retirer cette adresse de toutes vos listes de diffusion, bases de
   prospection et outils d'envoi — vos propres envois comme tout envoi pour le compte d'un
   mandant, d'une filiale ou d'un sous-traitant (art. 21(3) RGPD : le droit d'opposition à la
   prospection est absolu et sans justification ; il ne peut être borné à une liste ni à un
   expéditeur) ;
3. d'effacer cette adresse et les données associées de vos systèmes, après avoir répondu
   exhaustivement aux demandes précédentes, lorsqu'elles ne sont pas nécessaires à une autre
   finalité légitime (art. 17 RGPD) ;
4. de me communiquer une copie des données personnelles que vous détenez à mon sujet et les
   catégories de destinataires auxquels elles ont été divulguées (art. 15 RGPD) ;
5. de me fournir la preuve du consentement sur lequel vous fondez cet envoi (art. 7 RGPD : la
   charge de la démonstration du consentement repose sur le responsable de traitement) ;
6. de me confirmer par écrit les actions réalisées dans un délai d'un mois (art. 12(3) RGPD) et,
   à défaut d'action, de m'en indiquer les motifs ainsi que mon droit d'introduire une
   réclamation auprès de la CNIL (art. 12(4) RGPD) ;
7. de transmettre la présente demande à votre délégué à la protection des données.

Je ne consens à aucun traitement ultérieur de cette adresse à des fins de prospection. Merci
de traiter la présente demande comme un exercice formel de mes droits et de répondre dans le
délai d'un mois prévu à l'article 12(3) du RGPD.

Veuillez agréer, Madame, Monsieur, l'expression de mes salutations distinguées.

[nom]

[Foreign sender: insert here, above the French text, a complete translation of the same content
into the recipient's language, with the statement "The French version of this request is the
authoritative text, as I am resident in France." at the head of the translation.]
```

Attention points:

- Foreign sender: prefix the subject with "Official GDPR request" (it triggers the dedicated processing circuits and makes the one-month deadline incontestable), followed by the base-language subject.
- Art. 21(3) makes the objection to direct marketing absolute: the recipient can neither refuse it nor demand a justification.
- Complete request by default: every concerned right is exercised; only the data subject decides an eventual reduction (keeping only the objection, for example), never the model nor the agent.
- Foreign sender: bilingual message — translation into the recipient's language first, then the base text of the same content, each complete; the statement that the authoritative version prevails appears in both languages; in case of divergence, the base text prevails. For a data subject resident in France the base text is French (official language of their country).
- US company certified EU-U.S. DPF: mention the DPF recourse (dataprivacyframework.gov) and the CNIL complaint in the follow-up.
- Do not reveal, in this message, for which service the address is a legitimate identifier: each recipient receives only what concerns it.

## Model E: address reused by a third party, alert to the origin company

Recipient: the company for which the address is a legitimate identifier (for example a SaaS account), when an unrelated third party sends prospecting to that address. This message is not the formal GDPR request against the sender: that is Model D.

Objet : My account email address used by a third party for unsolicited commercial email

```text
Hello,

I use the email address [address] as my credentials for [service].

I recently received an unsolicited commercial email from an unrelated company, [sending company],
sent to this exact address. The email concerned [subject], a topic I have never had any
relationship with.

I never agreed to my email address being used, shared, sold or transmitted to any third party for
marketing purposes.

I request that you:
1. Investigate whether my email address (or other account data) has been shared, leaked, sold or
   misused, intentionally or otherwise;
2. Confirm the outcome of this investigation in writing;
3. Ensure that my address is not used for any purpose other than my [service] account.

For reference, the email was sent by [sending company] and cites a marketing subscription I
never created on any of its services.

Regards,
[name]
```

## Follow-up: deadlines and reminders

Deadlines (Art. 12(3) GDPR, re-verify the text in force):

- The reply is due within one month of receipt of the request. Compute the exact deadline date at sending and register it (calendar/agenda, or the existing monitoring routine).
- An extension by two further months is possible for numerous or complex cases, only if the controller informs the data subject, within the first month, of the reasons for the extension. Without that information within the first month, the failure to answer is already constituted.

At the deadline, check the reply and act:

- complete reply: close the case, archive the reply;
- reply with a precise promised date: add a reminder at the promised date; at that date, effective reply, otherwise complaint;
- incomplete or evasive reply: bounce (see the next section);
- silence: reminder (Model F) then complaint if the reminder stays unanswered, or complaint directly (Art. 77): the complaint is receivable as soon as the one-month period has expired, a reminder is not a precondition.

The reminder references the initial request (date, proof of receipt) and sets a new short deadline. Deadlines, reminders and replies are recorded in the case log.

### Model F: reminder after silence (French template)

Objet : Relance — demande RGPD officielle du [date] restée sans réponse (art. 12(3) RGPD)

```text
Madame, Monsieur,

Le [date], je vous ai adressé une demande officielle au sens du RGPD (art. 7, 12, 14, 15, 17 et
21), réceptionnée par vos soins le [date de réception]. Le délai d'un mois prévu à l'article
12(3) du RGPD est expiré depuis le [échéance] ; je n'ai reçu de vous aucune réponse, ni
l'information des motifs d'une éventuelle prorogation que cet article exige.

Je vous demande de répondre sans délai à chacune des demandes numérotées de mon courrier du
[date]. À défaut de réponse complète au [nouveau délai court, ex. 10 jours], je saisirai la
CNIL d'une réclamation (art. 77 RGPD), en produisant ma demande, la preuve de sa réception et
votre silence.

Veuillez agréer, Madame, Monsieur, l'expression de mes salutations distinguées.

[nom]
```

## Incomplete or evasive reply: bounce

Recurring replies to invalidate:

- the origin of the data referred to the privacy policy or the website;
- "you may have consented with one of our partners", without designating the partner used;
- a list of possible sources (sometimes a dozen), without designating the one that actually supplied the address.

Why these replies do not satisfy the obligations:

- Art. 14(2)(f) GDPR: when the data was not collected from the data subject, the information due includes "toute information disponible quant à leur source" (all available information as to its source); Art. 15(1)(g): the right of access includes the communication of that same information. The source actually used, with its full identification (identity and contact details of the third party or parties, date and circumstances of the obtaining), is due, not hypotheses nor a list of potential partners;
- Art. 14(3)(b): that information was due at the latest at the time of the first communication with the data subject, i.e. from the sending of the email;
- Art. 12(1): the information must be concise, transparent, intelligible and easily accessible. A referral to a web page is only an answer if that page directly, without any further step, gives the precise answer concerning the requester's personal situation; a page listing possible cases without indicating which one applies, or leaving the requester to keep searching, is not one;
- the burden is not on the data subject to write to every potential source to find the origin of their own data: the demonstration rests on the controller (transparency and accountability principles, Art. 5(1)(a), 5(2) and 12(2)).

Conduct: answer point by point, quote the received reply, require the exact source with its full identification, set a short deadline, announce the CNIL complaint (Art. 77) otherwise. Record the exchange in the case folder.

### Model G: bounce on an incomplete or evasive reply (French template)

Objet : Demande RGPD du [date] — réponse incomplète : la source exacte reste due (art. 14(2)(f))

```text
Madame, Monsieur,

En réponse à ma demande du [date], vous indiquez que mon adresse proviendrait de [citation de
la réponse reçue : votre politique de confidentialité / un partenaire non désigné / l'une des
sources suivantes : ...]. Cette réponse ne satisfait pas aux obligations du règlement :

- l'article 14(2)(f) impose de fournir toute information disponible quant à la source des
  données : la source effectivement utilisée pour obtenir mon adresse, avec son identification
  complète (identité et coordonnées du ou des tiers concernés, date et circonstances de
  l'obtention), et non une liste de sources possibles ou un renvoi à votre politique de
  confidentialité ;
- cette information était due au plus tard au moment de la première communication avec moi
  (art. 14(3)(b)) ;
- l'article 12(1) exige une information concise, transparente, intelligible et aisément
  accessible : un renvoi à une page web ne répond à ma demande que s'il me donne
  directement, sans démarche supplémentaire de ma part, la réponse précise concernant ma
  situation personnelle, et non une liste de cas possibles sans indication de celui qui
  s'applique ;
- il ne m'appartient pas d'interroger chacune des sources que vous évoquez pour retrouver
  l'origine de mes propres données : cette charge repose sur vous, responsable du traitement
  (art. 5(2) et 12(2) RGPD).

Je vous demande de me communiquer la source exacte et son identification complète au [délai
court, ex. 10 jours]. À défaut, je saisirai la CNIL d'une réclamation (art. 77 RGPD), en
joignant ma demande initiale, votre réponse incomplète et la présente.

Veuillez agréer, Madame, Monsieur, l'expression de mes salutations distinguées.

[nom]
```

## Filing on SignalConso

1. signal.conso.gouv.fr, choose the category (official list verified 05/11/2026, labels reconfirmed 28/11/2026; complete inventory of the 19 categories with direct filing links, thematic pages and routing rules in the support file `references/signalconso.md` — re-scan only if the site structure changes, not for each report):
   - "Travaux et rénovations" (artisan, pompe à chaleur, ...): the most precise for any call, SMS or visit under the pretext of energy savings (Linky, heat pump, insulation, photovoltaics, state subsidies). Direct filing: https://signal.conso.gouv.fr/fr/travaux-renovation/faire-un-signalement
   - "Démarchage abusif" (incessant unwanted calls, door-to-door, spams, SMS): preferred when the pretext is not energy (bank, insurance, telephony) or when the caller stays unidentified. Direct filing: https://signal.conso.gouv.fr/fr/demarchage-abusif/faire-un-signalement
   - "Eau, gaz, électricité, carburant et recharge électrique": disputes with an energy supplier, not the prospecting itself.
   - "Banque, assurance, mutuelle" includes a telemarketing sub-theme.
   - Other available categories: "Achats en magasin"; "Achats sur Internet"; "Internet (hors achats)"; "Téléphonie, fournisseur d'accès internet, média"; "Transports en commun, voyages, loisirs"; "Cafés et restaurants"; "Voiture, vélo, autres véhicules"; "Démarches administratives"; "Secteur de la santé"; "Services aux particuliers"; "Recouvrement amiable de créance".
   - Filing flow: `https://signal.conso.gouv.fr/fr/{categorie}/faire-un-signalement` (5-step wizard; an in-progress report is lost on language change).
2. Search the company by SIREN (more reliable than the name); select the active establishment.
3. No identifiable company: file against "professionnel non identifié" with the number.
4. One report per targeted company; keep a copy of each filing and its date.
5. Complementary report to the national energy ombudsman for energy topics, and CNIL complaint in case of no GDPR answer within one month.

## CNIL complaint (Art. 77) online

For any CNIL complaint (no answer to a rights request within one month, prospecting despite objection, and so on), full procedure in the support file `references/cnil-complaint.md` (teleservice access, form steps, attachment constraints, structure of the « objet / situation rencontrée » text, full complaint PDF structure, follow-up after filing):

1. Online form: https://demarche.services.cnil.fr/plaintes/plainte-en-ligne/
2. Language: the complaint is written in French — the teleservice and the examination are French — even if the prior GDPR request (Model D) carried a translation for a foreign sender.
3. Attachments: 5 MB max per file; accepted formats pdf, png, jpeg, jpg, doc, docx, rtf, txt, odt, xls, xlsx, csv, ods; .eml and .html are refused: convert everything to PDF first.
4. Structure the text as "objet / situation rencontrée", with dates, the legal articles and the traceable steps (first request, deadline, absence of answer); when applicable, the repeated and continuous character of the breaches and the graduated escalation of the demands. The complaint PDF attached as a piece carries the full structure: identification of the target organisation (SIREN, register and DPO-directory checks with dates), reasoned breaches, annexes table.
5. Keep the complaint reference returned by the service for follow-up.

## Common Pitfalls

- Announced location of the caller: unreliable data. Never filter candidates on that criterion.
- Deregistered company: reporting a deregistered entity wastes time and falsifies the report; always verify the status on the day of the call and of the report.
- Single heard name: treat every phonetic variant, audibility is often poor.
- "Geographic" number: ranges such as 02 21, 02 70, 03 77, 04 24, 05 68, 09 48 are massively used by call centres; the area code does not locate the caller.
- Hasty attribution: never assert that the identified company is the author of the call without proof; write the analysis and its uncertainty level in the message.
- Rotten websites: extract data from legal pages, not from commercial pages (misleading about certifications or "engineering offices").
- Presumed subscription in the email footer: the mention of a subscription in an unsolicited email is an allegation of the sender; keep the original email as contrary proof.
- Unsubscribe link wrongly used on an unsolicited sending: the click proves nothing (no opposable trace), often removes the address only from the routing tool or the single list, says nothing about the data source (Art. 14) and confirms the activity of the address.
- Unsubscribe link with a limiting or ambiguous wording ("from me", unqualified scope, hardly readable presentation): no wording is prescribed, but the criteria of L. 34-5 CPCE and GDPR Art. 21(4) may not be met; record the defects in the case file and still do not use the link.
- Loading the images of a prospecting email triggers the opening pixel: extract the URLs and tokens from the raw .eml HTML, never display remote images.
- DMCA or commercial contact is not a GDPR channel: target the address designated by the privacy policy (privacy@, dpo@, or an address named as DPO in the text).
- Variable legal-page URLs: /terms, /terms-of-service, /privacy, /privacy-policy, /contact can all be 404 or exist; try several before concluding an address is unpublished.
- US company without DPO: absence from the CNIL directory is normal (no mandatory designation in the US); target the privacy@ contact and, if applicable, the EU-U.S. DPF recourse.
- A brand that changed hands can have several successive controllers: identify the entity of the day before writing.
- Unverified case-law citation: a sentence quoted from a decision can come from the statement of the plea (the lawyer's argument), not from the court's own reasoning, and the court can even declare that branch inadmissible (new plea). Before citing a decision, verify in the full text (PISTE/Légifrance) that the quotation sits in the court's answer and that the branch was not dismissed. Public Légifrance links: court decisions https://www.legifrance.gouv.fr/juri/id/<JURITEXT or CETATEXT>, CNIL deliberations https://www.legifrance.gouv.fr/cnil/id/<CNILTEXT id> — do not confuse the two paths.

## Validation

- [ ] Every cited legal article re-verified on Légifrance at the time of use, with its link in the written request.
- [ ] Company verified on at least two independent registries, active status on the day of the call and of the report, dated verification.
- [ ] Attribution stated with its confidence level, never asserted without proof.
- [ ] Unsubscribe link not used; absence or dubious wording of the link recorded in the request or the case file.
- [ ] Tracking pixel and tracking tokens observed from the raw .eml, images never loaded; sending dated against 14/07/2026.
- [ ] Privacy contact verified before sending, and the exact page designating it archived and filed.
- [ ] Message anonymised (no identity data), minimal (the request does not confirm an active number or address beyond the necessary).
- [ ] Request dated, one-month deadline stated (Art. 12(3)), copy of every sending kept in the case file with its date.
- [ ] Rights request complete by default (objection, erasure, source, proof of consent, confirmation, DPO forwarding); any reduction decided by the user, never by the model.
- [ ] Case follow-up folder opened and maintained (original email, verification, page archives, request with receipts, replies, chronological log); pages justifying the recipient archived and their relevant excerpts quoted in the request.
- [ ] Requester reminded that they remain responsible for the content of the request; they reviewed it before sending: facts correct, content limited to the strict necessary.
- [ ] Response deadline computed and registered (calendar/agenda or monitoring routine); at expiry the applicable branch applied: closure, promised date reminder, bounce on an incomplete reply, or reminder/complaint.
- [ ] CNIL complaint (if filed) written in French, « objet / situation rencontrée » text structured, full complaint PDF attached with the annexes table.
