# CNIL complaint (Art. 77 GDPR) — online filing

Support file of the `fr-gdpr-unsolicited-marketing` skill: preparing, filing and tracking an
online complaint with the CNIL (French data protection authority), Article 77 GDPR.

## Language rule

The complaint itself is written in French: the teleservice and the examination are French. A
prior GDPR request sent in English (Model D) changes nothing: the complaint is always in French.

## Stable data of the complainant

- Correspondence email with the CNIL: [email account of the teleservice, kept distinct from the
  address targeted by the prospecting].
- « Mes coordonnées pour les échanges avec vos services (CNIL) » block of the complaint: name,
  « Courriel : [email] », « Adresse postale : [postal address] », then a line « Précision :
  l'adresse communiquée à <organisme> lors de <inscription/achat> était <adresse utilisée> »
  whenever it differs from the CNIL email.

## Teleservice access

- Direct filing link: https://demarche.services.cnil.fr/plaintes/plainte-en-ligne/
- General entry page: https://www.cnil.fr/fr/plaintes (button « Déposer une plainte en ligne »);
  framing page: https://www.cnil.fr/fr/adresser-plainte.
- Authentication: CNIL account (email + password) or France Connect. The account serves the
  follow-up of the case and the exchanges with the complaints department.

## Form steps (recorded 2026-11-23)

1. Identification of the target organisation: search by SIRET/SIREN (the most reliable), then
   confirmation of the name and address proposed by the teleservice. Verify that the proposed
   entity is indeed the controller (trade name, website, head office) before confirming.
2. Object of the complaint: field « Décrivez précisément l'objet de votre plainte », then
   « Précisez la situation rencontrée » with three expected points:
   a. circumstances leading to seize the CNIL;
   b. exchanges with the organisation: date, summary, copy attached;
   c. other parallel actions (complaint, court, other authority).

   The « situation rencontrée » field is plain text: remove bold markers when pasting; dashes
   and line breaks pass as they are.
3. Supporting documents (exact constraints):
   - maximum size per file: 5 MB;
   - accepted types: pdf, png, jpeg, jpg, doc, docx, rtf, txt, odt, xls, xlsx, csv, ods;
   - consequences: `.eml` and `.html` are NOT accepted. Convert emails and screenshots to PDF
     before upload. `.jpg` files under 5 MB are accepted as they are.
   - proven practice: generate one complete PDF dossier, item by item (complaint + chronology +
     annex A, B, C... with the email contents), upload it together with the PDF of the complaint
     alone; add the original `.jpg` photos when they are the material proof.
4. Summary, then filing receipt with a reference in the format `44-XXXXXX`.

## Case follow-up folder

The case follow-up folder (original email as .eml, dated identification and verification, full-page archives of the pages, sent request with its sending and delivery receipts, replies, reminders, chronological log) feeds the complaint directly: the chronology of point 4, the proofs of receipt and the annexes table (point 11) are composed from its elements. Attach each piece as a dated annex; .eml and .html files are converted to PDF beforehand (constraints below).

## Structure of the « objet / situation rencontrée » text

Write a self-contained text (the examiner reads this field before opening the attachments):

1. One object sentence: « Plainte pour prospection par courriel sans consentement préalable,
   poursuite après opposition, et défaut de réponse à une demande d'exercice des droits
   (art. 77 RGPD). »
2. Identification of the target organisation: legal form, SIREN, SIRET of the head office,
   head office, trade names and domains operated, status verified in the national register of
   enterprises with the verification date; check of the CNIL DPO directory with its date
   (« aucun délégué à la protection des données n'est enregistré pour son SIREN »); privacy
   contact published by the company, with the reference to the article of its privacy policy
   (archived copy attached).
3. Circumstances: how the organisation obtained the address (product registration, purchase,
   unknown origin), why this is not a consent to prospecting, with the enumeration of the three
   missing elements at collection time: no information that the data would serve prospecting;
   no request for consent; no free and easy means to object.
4. Dated facts: prospectings received (date, subject, sender), rights request sent (date,
   recipients, rights invoked), receipt proven (delivery reports and, when available, read
   receipts showing internal reception: compliance function, management), silence past the
   one-month deadline (Art. 12(3)), prospectings after the objection.
5. Alleged breaches with legal basis:
   - Art. L. 34-5 CPCE (prior consent; explicitly rule out the existing-customer exception of
     L. 34-5 II when the information at collection and the objection means were missing);
   - Art. 7 GDPR (the burden of proof of consent rests on the controller);
   - Art. 21(2)-(3) GDPR (absolute objection to prospecting);
   - Art. 12(3)-(4) GDPR (one-month deadline; obligation to inform of the reasons of inaction
     and of the right to lodge a complaint, distinct from the deadline);
   - Art. 5(1)(b) GDPR (incompatible purpose: data collected for a determined purpose reused
     for prospecting, a purpose not announced at collection).

   Cite a retention-period breach ONLY if the period announced by the privacy policy has
   actually expired at the filing date.
6. Repeated and continuous character (when applicable): multi-year chronology of the breaches
   and graduated escalation of the complainant's steps (simple request → written objection →
   oral reminder → formal rights request → complaint), to invoke for Art. 58 and 83.
7. Compliance history of the company (when applicable): prior CNIL transfer authorisations,
   binding corporate rules, registered DPO: the company cannot ignore the obligations; the
   breaches are not isolated negligences.
8. Exchanges with the organisation: summarise (dates, recipients, silence) and refer to the
   attached annexes.
9. Parallel actions: state « aucune » if that is the case (CNIL complaint, court, other
   authority).
10. Requests to the CNIL, graduated: stop the prospecting and confirm the deletion of the data;
    find the breaches and use the corrective or sanction powers (Art. 58); check the general
    compliance (traceability of consents, information at collection, respect of the objection)
    and keep the complainant informed.

Target length: 2,000 to 4,000 characters; some teleservice fields truncate beyond that. The
field text must stay coherent with the complaint PDF attached as a piece.

## Full complaint PDF (attachment)

Besides the field text, the filing attaches the PDF of the full complaint (and when useful one
single PDF dossier, item by item: complaint + chronology + annexes). Proven structure
(complaint 44-177025):

1. Header: recipient « CNIL, Service des plaintes », filing mode (teleservice), date.
2. Complete object sentence.
3. Identification paragraph of the target organisation: elements of point 2 above, with the
   verification dates (national register of enterprises, DPO directory).
4. Block « Mes coordonnées pour les échanges avec vos services (CNIL) » followed by the line
   « Précision : l'adresse communiquée à <organisme> lors de <fait> était <adresse> ».
5. Context / origin of the data section with the enumeration of the three missing elements at
   collection time.
6. Numbered dated facts, with references to the annexes.
7. Alleged breaches (a, b, c, d...), each in a reasoned paragraph with its legal basis.
8. « Repeated and continuous character » section when applicable (point 6 above), with the
   graduated escalation of the steps.
9. Numbered requests to the CNIL (point 10 above).
10. Closing formula and signature.
11. Annexes table: annexe | date | description | original file.

## After filing

- Note the reference `44-XXXXXX` immediately; it is the identifier of all exchanges.
- Case follow-up link (rule established 2026-11-23 on complaint 44-177025):
  `https://demarche.services.cnil.fr/plainte-en-ligne/<NNNNNN>/` where `<NNNNNN>` is the
  reference without the « 44- » prefix (example: 44-177025 gives
  https://demarche.services.cnil.fr/plainte-en-ligne/177025/). The CNIL acknowledgement of
  receipt contains this link; follow it and archive it in the case folder.
- Follow-up exclusively from the CNIL account, case follow-up page (case messaging); keep the
  messages received from the CNIL in the case folder.
- Rename the case folder with the reference (convention: one folder per reference).
- The CNIL does not obtain damages and cannot act as a mandatary: a court action on the merits
  (Art. 79 GDPR) remains possible separately.

## Pitfalls

- Confirming a company on the SIRET alone without verifying the trade name / website targeted
  by the facts: risk of targeting a non-controller entity of the group.
- Uploading `.eml` or `.html` files refused by the form: convert everything to PDF beforehand.
- Files over 5 MB: compress or convert (watch the readability of screenshots).
- Mentioning an expired retention period when it is not: weakens the complaint; contest only the
  incompatible purpose while the period still runs.
- Asserting a number-to-company link: rest it on the caller's declaration until independent
  proof exists, and say so in the complaint (« le rattachement de ce numéro repose sur la
  déclaration de l'appelant »).
- Pasting rich text into the « situation rencontrée » field: plain-text field, remove bold
  markers before pasting; dashes and line breaks pass as they are.
- Read receipts: proofs of internal reception (compliance function, management informed) to
  attach as annexes, in addition to the delivery reports.
