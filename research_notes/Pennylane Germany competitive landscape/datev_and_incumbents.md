# DATEV and German Accounting-Software Incumbents: Cloud Migration and Vulnerabilities

Research date: 2026-12-06. Method note: www.datev.de could NOT be fetched directly from this research environment (host blocked), so DATEV first-party facts below come from search-engine extracts of datev.de pages/PDFs plus trade press. Those extracts were not read in full. Check key numbers against the original pages before publishing. Forum and vendor-blog claims are flagged as such.

## 1. DATEV eG: structure, size, market position

### Takeaway
DATEV is a Nuremberg cooperative owned by about 40,000 members (mostly Steuerberater). FY2025 revenue was €1.65bn (+9%), and 45.9% of it came from cloud. It reached about 1.01m customers by mid-2026. It is the de-facto monopoly platform of German tax-advisory firms: estimates of firms using at least one DATEV product range from about 80% to over 90%.

### Cited Findings
- FY2025 revenue was €1.65bn, +9% vs 2024 (€1.514bn). Operating result was €132.3m (prior year €92.8m). Member rebate was 5.0% of eligible turnover, which meant €63.6m net paid to members for 2025 (2024: €59.0m). The annual report is dated April 2026. — [DATEV Geschäftsbericht 2025](https://www.datev.de/content/dam/markenassets/unternehmenskommunikation/geschäftsberichte/DATEV_Geschäftsbericht_2025.pdf); [DATEV press: "DATEV steigert Umsatz und Kundenbasis"](https://www.datev.de/web/de/berufsgruppenuebergreifend/presse/presseinformationen/meldungen-2026/datev-steigert-umsatz-und-kundenbasis)
- Membership is "over 40,000". A July 2026 DATEV release cites 40,176 members and 9,015 employees; the reference date is unclear. — [DATEV "Der große Wert der Stabilität"](https://www.datev.de/web/de/berufsgruppenuebergreifend/nachrichten/aus-der-genossenschaft/der-grosse-wert-der-stabilitaet)
- Cloud revenue in 2025 was €756.6m, or 45.9% of total revenue (press release of 27 March 2026). Customers rose 23.8% to about 927,900 at year-end 2025. — [cloudcomputing-insider](https://www.cloudcomputing-insider.de/zwischen-rekordzahlen-und-zukunftsplaenen-datev-zieht-bilanz-a-199524c68d16d30cdc171c224aac9ab0/); [Handwerksblatt](https://www.handwerksblatt.de/betriebsfuehrung/datev-waechst-cloud-services-und-ki-fuer-rechnungswesen-und-personal)
- At the 2026 annual press conference (H1 status to 30 June 2026), H1 revenue was €881m, about €71m above H1 2025, and the customer count passed 1.01 million. — [Handwerksblatt "Datev knackt Millionen-Marke bei den Kunden"](https://www.handwerksblatt.de/betriebsfuehrung/datev-knackt-millionen-marke-bei-den-kundinnen-und-kunden); [DATEV press: "DATEV mit Cloud-Angeboten weiter auf Wachstumskurs"](https://www.datev.de/web/de/berufsgruppenuebergreifend/presse/presseinformationen/meldungen-2026/datev-mit-cloud-angeboten-weiter-auf-wachstumskurs)
- Customer growth is partly SMEs, not only advisory firms: the jump to over 1m customers is far above the roughly 40k members. My inference is that this reflects direct "Unternehmen"/SME users (Unternehmen online, Lohn, MyDATEV, e-invoicing). DATEV did not break this down in the extracts I saw.
- Payroll scale: in 2025 an average of 14.9 million employees per month received a payslip from a DATEV system. This is a secondary source (payroll site), not verified against DATEV. A DATEV whitepaper references payroll services for over 1.5 million companies; the extract was garbled. — [payroll-fuchs](https://payroll-fuchs.de/themen/datev-lohnabrechnung/); [DATEV whitepaper Personalwirtschaft](https://www.datev.de/content/dam/markenassets/themen-und-produktgruppen/zielgruppen/steuerberater/personalwirtschaft/whitepaper_personalwirtschaft_stb.pdf)
- Market share among tax firms has no authoritative recent study:
  - Several 2025-26 articles claim "over 90% of German tax firms use at least one DATEV product". — [steuerboard / systemhaus aggregations](https://steuerboard.com/blog/datev-alternativen)
  - A vendor comparison cites about 80% DATEV share. — [steuerboard DATEV vs ADDISON](https://steuerboard.com/vergleiche/datev-addison-vergleich)
  - A Pfab/FFI brochure estimates 80-90% for DATEV, Addison and Agenda combined. — [tax-tech.de FFI brochure](https://tax-tech.de/Brosch%C3%BCren/FFI_Auswahl_und_Nutzung_der_passenden_Kanzleisoftware.pdf)
  - The last independent survey I found is RWTH Aachen 2010 (old): DATEV 51% "most used", ADDISON 24%. — [RWTH IIF 2010](https://www.iif.rwth-aachen.de/site/assets/files/1238/ergebnisse_stb__2010.pdf)
- January 2026 incident: a LODAS payroll data error displayed trial payroll runs with personal salary data to other clients. — [Security-Insider](https://www.security-insider.de/datev-datenpanne-2026-lodas-lohnabrechnungen-a-b32c9d9434fefd4079a4564cd4e94824/)

### Inferences
- The cooperative model has two effects. It ties members financially (an annual rebate of about 5% of spend) and politically (members are owners). This raises switching friction beyond the technical lock-in.
- Cloud is still well under half of DATEV revenue. Most of the installed base runs on-prem or hosted (DATEVasp/partner-ASP) desktop software that must be migrated in 2026-2029, which opens a window of disruption.

### Gaps
- No independent 2025-26 market-share study for tax-firm software. Shares for Addison, Agenda, Stotax and Simba are unknown.
- No official DATEV split of the ~1m customers into firms vs. direct SMEs, and no count of SMEs whose books run in DATEV via their Steuerberater. Commonly cited "2.5m+ companies" figures were not found in 2025-26 sources.

## 2. Migration deadlines and what is forced on firms

### Takeaway
DATEV deliberately has not published a single switch-off date. The firm dates found are these:
- Licences: the new user-licence model replaces all licence types by 31.12.2027.
- EÜR: cloud-only from tax period 2026 (other sources say 2027).
- Lohnsteuer-Ermäßigung: on-prem fully replaced by cloud from application year 2028.
- Gesonderte Feststellung: on-prem fully replaced by cloud from assessment period 2028.
- DATEV Mittelstand Faktura: discontinued 31.12.2026.
- Trade press reports on-prem ending "end of 2029", linked to Microsoft SQL Server licensing; DATEV has not confirmed this.

Firms are assigned individual migration windows via an "Umstellungscockpit".

### Cited Findings
- DATEV's own wording:
  - "Ab 2027 starten die ersten großen Umstellungen." — [DATEV Unternehmen FAQ "Der Weg in die Cloud"](https://www.datev.de/web/de/unternehmen/loesungen/themen-im-fokus/der-weg-in-die-cloud/faq)
  - DATEV's FAQ page is titled "Warum gibt es keinen festen Zeitplan für den Umzug?" — [DATEV FAQ](https://www.datev.de/web/de/berufsgruppenuebergreifend/nachrichten/themen-im-fokus/der-weg-in-die-cloud/die-wichtigsten-antworten-zum-umzug-in-die-cloud)
  - On-prem products continue to receive legal and technical-compatibility maintenance until their individual discontinuation date, but no further functional development. — [DATEV Portfolioentwicklung FAQ](https://www.datev.de/web/de/berufsgruppenuebergreifend/ueber-datev/portfolio/portfolioentwicklung-bei-datev/faq)
- Accounting: "DATEV Rechnungswesen wird der Cloudnachfolger von DATEV Kanzlei-Rechnungswesen". No official end date for Kanzlei-Rechnungswesen was found. — [DATEV Umstieg Cloud – Rechnungswesen](https://www.datev.de/web/de/steuerberatung/themen-im-fokus/umstieg-cloud-vorbereiten/rechnungswesen); [DATEV-Community thread (June 2026) on abolition of Kanzlei-Rechnungswesen](https://www.datev-community.de/t5/Betriebliches-Rechnungswesen/Datev-Abschaffung-von-Kanzlei-Rechnungswesen/m-p/522771)
- A partner (GBC) presentation hosted on datev.de gives indicative dates only: "Kanzlei Management Next" replaces internal organisation in 2027, and "Finanzbuchhaltung Next" replaces bookkeeping step by step in 2028. — [GBC Zusammenarbeit Kanzlei Mandant (PDF on datev.de)](https://www.datev.de/content/dam/markenassets/unternehmenskommunikation/pdf/niederlassungen/kiel/GBC_Zusammenarbeit_Kanzlei_Mandant%20(1).pdf)
- Tax programs (DATEV "Ausblick Produktfreigaben", via search extract):
  - Lohnsteuer-Ermäßigung: cloud fully replaces on-prem from application year 2028.
  - Gesonderte Feststellung: cloud fully replaces on-prem from assessment period 2028.
  - EÜR: forms must be declared via the cloud from tax period 2026. A separate DATEV extract says "EÜR cloud-only from 2027", so the sources conflict on year.
  - Source: [DATEV Ausblick](https://www.datev.de/web/de/berufsgruppenuebergreifend/nachrichten/rund-um-die-datev-programme/ausblick)
- Licensing: the new user-licence model "löst die bisherigen Lizenzarten bis Ende 2027 ab". 31.12.2027 is the mandatory licence-model switch date, not a general shutdown date. — [DATEV Portfolioentwicklung FAQ](https://www.datev.de/web/de/berufsgruppenuebergreifend/ueber-datev/portfolio/portfolioentwicklung-bei-datev/faq); [visgenix blog](https://www.visgenix.com/blog/datev-it-steuerberater)
- Product discontinuation: DATEV Mittelstand Faktura is discontinued as of 31.12.2026. — [DATEV Kündigungen/Leistungsänderungen: Mittelstand Faktura](https://www.datev.de/web/de/berufsgruppenuebergreifend/nachrichten/rund-um-die-datev-programme/kuendigungen-und-leistungsaenderungen-von-produkten/datev-mittelstand-faktura)
- The "end of 2029" date comes from trade press and is unconfirmed by DATEV:
  - SPECTRUM-News (Dec 2025) writes that on-prem DATEV software will no longer exist from end of 2029. It links this to Microsoft reportedly licensing DATEV's SQL Server use only until 31.12.2029, and itself questions whether the date is firm. — [SPECTRUM-News "DATEV goes Cloud" (PDF)](https://www.spectrum-news.de/fileadmin/user_upload/PDF/SPECTRUM-NEWS_DATEV_goes_Cloud.pdf)
  - Community users repeat a rumour of a 2030 end of on-prem SQL with Azure as the only option. Others note SQL Server 2025 has extended support to 2036. — [DATEV-Community "Der Terminalserver ist tot"](https://www.datev-community.de/t5/Technisches-zu-Hardware/Der-Terminalserver-ist-tot-Client-Server-auch/m-p/552400)
  - Systemhaus explainers (2026) say DATEV has named no switch-off date for local installs. — [BES Systemhaus](https://bes-systemhaus.de/datev-cloud-umstellung-2026/); [Clara blog on Umstellungscockpit](https://clara-agent.de/ressourcen/blog/datev-cloud-migration-2026)
- Sequencing per a 2026 explainer: migration of Kanzleimanagement accelerates from autumn 2026, followed by Lohn, Finanzbuchhaltung and Steuern. Firms learn their own window via the "Umstellungscockpit". This is a third-party blog. — [Clara blog](https://clara-agent.de/ressourcen/blog/datev-cloud-migration-2026)
- DATEVasp / IT-outsourcing: "DATEV Cloud-Lösungen unterstützen ausschließlich Leistungen mit zentralen Mandanten. Eine Umstellung anwendungsspezifischer Leistungen in die Cloud wird nicht möglich sein." This means data-structure clean-up is required before migration. — [DATEV Portfolioentwicklung FAQ](https://www.datev.de/web/de/berufsgruppenuebergreifend/ueber-datev/portfolio/portfolioentwicklung-bei-datev/faq)
- Document archives (DMS): automated transfer is planned, but "Ganz ohne Vorbereitung wird die Migration jedoch nicht in jedem Fall möglich sein". Shrinking documents or converting formats may be required. — [DATEV Portfolioentwicklung FAQ](https://www.datev.de/web/de/berufsgruppenuebergreifend/ueber-datev/portfolio/portfolioentwicklung-bei-datev/faq)
- DATEV publishes a preparation guide ("Leitfaden Entwicklungspfad Cloud Vorbereitung"). It also tells auditors "Der Umstieg in die Cloud ist unvermeidbar – und er beginnt jetzt". — [Leitfaden PDF](https://www.datev.de/content/dam/markenassets/themen-und-produktgruppen/zielgruppen/steuerberater/portfolioentwicklung/Leitfaden_Entwicklungspfad_Cloud_Vorbereitung.pdf); [DATEV WP page](https://www.datev.de/web/de/wirtschaftspruefung/loesungen/themen-im-fokus/ihr-weg-in-die-cloud/beginnen-sie-jetzt-mit-den-vorbereitungen-)
- SmartLogin: there is no discontinuation. SmartLogin administration moved out of the "Service-Anwendungen" into a SmartLogin admin app in MyDATEV on 16.6.2025. — [DATEV Magazin](https://www.datev-magazin.de/produkte-services/datev-smartlogin-neue-verwaltungsfunktionen-fuer-kanzleien-139568); [DATEV SmartLogin FAQ](https://www.datev.de/web/de/berufsgruppenuebergreifend/mydatev/cloud-sicherheit/anmeldeverfahren-bei-datev/datev-smartlogin/hilfe-und-haeufige-fragen-zu-datev-smartlogin)
- DATEV Unternehmen online is not being discontinued. DATEV's CEO cites it as the established cloud offering with positive development (JPK 2026). — [Handwerksblatt](https://www.handwerksblatt.de/betriebsfuehrung/datev-knackt-millionen-marke-bei-den-kundinnen-und-kunden)

### Inferences
- The burden on firms is mostly organisational:
  - cleaning client master data into "zentrale Mandanten"
  - DMS clean-up
  - relicensing to per-user cloud licences by end-2027
  - re-training on new UIs
  - IT re-architecture, with terminal servers, ASP and partner-hosted setups losing their purpose
- Hardware costs fall. Recurring subscription costs and dependency on DATEV uptime rise.
- Rolling, firm-by-firm migration windows (2026-2029) create staggered "decision moments". A Pennylane sales motion could target firms whose window is approaching, because they must re-learn workflows anyway.
- ASP providers and DATEV-focused Systemhäuser lose a business model. They may become channel partners for alternatives.

### Gaps
- No official end-of-life date found for Kanzlei-Rechnungswesen, DATEVasp, or DATEV Arbeitsplatz on-prem as a whole.
- The 2029 SQL Server story is unconfirmed by DATEV.
- No firm-level cost estimate for migration was found.

## 3. Steuerberater perception: satisfaction, lock-in, UX, pricing

### Takeaway
I found no representative 2025-26 satisfaction survey of Steuerberater about DATEV. The evidence is anecdotal but consistent:
- price-increase anger (e.g. MyDATEV Kanzlei +43% on 1.1.2026, CPI-indexed annual increases)
- anxiety about cloud availability and loss of control ("DATEV, mir graut vor der Cloud")
- acknowledgement that switching the core system is very costly

### Cited Findings
- MyDATEV Kanzlei (article 66021):
  - A community thread (March 2026) reports a 43% price increase effective 01.01.2026. DATEV explained it as the end of introductory pricing; an introductory discount had applied for the first six months.
  - Another reply says prices rise automatically every year.
  - An older thread discusses a roughly 100% increase over two years, staggered from 01.02.2025 to 01.01.2026.
  - Source: [DATEV-Community "Preiserhöhung MyDATEV Kanzlei zum 01.01.2026 um 43%"](https://www.datev-community.de/t5/Office-Management/Preiserh%C3%B6hung-MyDATEV-Kanzlei-zum-01-01-2026-um-43/td-p/541681); [DATEV-Community "MyDatev Kanzlei – (positiver) Gamechanger?"](https://www.datev-community.de/t5/Office-Management/MyDatev-Kanzlei-postiver-Gamechanger/td-p/468465)
- A Trustpilot review cites a 2.5% p.a. CPI-linked adjustment for 2025 and 2026, with new T&Cs whose acceptance is then "requested". This is a single review. — [Trustpilot DATEV reviews](https://de.trustpilot.com/review/datev.de?page=3)
- Pricing for payroll: since January 2025, DATEV charges a cloud flat fee of €0.40 per employee paid per month. This is from a secondary source. — [payroll-fuchs](https://payroll-fuchs.de/themen/datev-lohnabrechnung/)
- DATEV's official pricing line: prices follow functional scope and added value, and a cloud application can be cheaper if its scope differs significantly from the on-prem version. — [DATEV Preisgestaltung](https://www.datev.de/web/de/berufsgruppenuebergreifend/ueber-datev/portfolio/preisgestaltung)
- Cloud anxiety, from the community thread "DATEV, mir graut vor der Cloud":
  - "Cloud-Lösung bedeutet aber, dass diese Cloud auch praktisch rund um die Uhr verfügbar sein muss. Wenn es da Probleme gibt, steht alles bei allen still."
  - "Wer trägt Ende zu Ende Verantwortung, wenn eine Kette aus DATEV plus Zusatzlösung hakt?"
  - Source: [DATEV-Community](https://www.datev-community.de/t5/Freie-Themen/DATEV-mir-graut-vor-der-Cloud/m-p/530499)
- Switching cost: comparison sites stress that changing the firm's core system is a considerable effort. They list ADDISON, Stotax, Agenda, TaxDome and Pennylane as alternatives; some of these sites are vendor-authored. — [steuerboard DATEV-Alternativen](https://steuerboard.com/blog/datev-alternativen)
- DATEV's own spring 2026 digitalisation survey (cited by CEO Mayr) found just over half of firms use AI regularly, vs about one third a year earlier. A DATEV survey 2024/25 names staff shortage as the biggest operational risk for firms. — [Handwerksblatt](https://www.handwerksblatt.de/betriebsfuehrung/datev-waechst-cloud-services-und-ki-fuer-rechnungswesen-und-personal); [ad-hoc-news](https://www.ad-hoc-news.de/boerse/news/ueberblick/steuerberater-mangel-digitale-kompetenz-wird-zur-eintrittskarte/68922546)

### Inferences
- The pain points Pennylane can exploit are these:
  - forced change plus rising subscription cost
  - staff shortage, which makes automation more valuable
  - frustration with UX
- Counter-forces are cooperative ownership, the rebate, and enormous switching costs. The more realistic wedge is the client-side bookkeeping workflow, not wholesale replacement of the firm system.

### Gaps
- No BStBK/DStV or independent satisfaction or NPS survey on DATEV found for 2025-26.
- No quantified churn data.
- No Handelsblatt/FAZ/heise coverage found in searches; this may exist but was not surfaced.

## 4. DATEV response to e-invoicing and AI

### Takeaway
DATEV is monetising AI fast: AI revenue nearly tripled in 2025, led by "Automatisierungsservice Rechnungen". The DATEV Copilot launched in MyDATEV in May 2026. DATEV positions structured e-invoices (from the B2B e-invoicing mandate) as fuel for automated booking via DATEV E-Rechnung, Unternehmen online and the TRAFFIQX network.

### Cited Findings
- AI revenue in 2025 almost tripled vs 2024. The top AI product is "Automatisierungsservice Rechnungen". DATEV plans to embed AI in all applications, so a separate AI revenue line will soon not make sense. — [Handwerksblatt](https://www.handwerksblatt.de/betriebsfuehrung/datev-waechst-cloud-services-und-ki-fuer-rechnungswesen-und-personal); [10min-ki-brief](https://10min-ki-brief.de/756-6-millionen-euro-cloud-umsatz-was-datev-dach-kmu-ueber-den-echten-ki-hebel-in-buchhaltung-und-hr-zeigt/)
- Automatisierungsservice Rechnungen has generated booking suggestions from invoices and booking history since 2021. It flags each suggestion as safe, uncertain or incomplete, and works best with structured e-invoice data. — [abiconsulting](https://abiconsulting.io/blog/datev-automatisierungsservice-rechnungen-vs-eigene-ki); [DATEV KI page](https://www.datev.de/web/de/berufsgruppenuebergreifend/ueber-datev/innovation/kuenstliche-intelligenz)
- DATEV Copilot, per third-party blogs:
  - available in MyDATEV since May 2026
  - for Steuerberater and Wirtschaftsprüfer only
  - covers text drafting, document analysis and summaries; an "Einspruchsgenerator" was announced
  - reportedly runs on Microsoft Azure in an EU data centre without training on the data; this claim comes from a single source and is not confirmed on DATEV's site
  - Sources: [abiconsulting DATEV Copilot](https://abiconsulting.io/blog/datev-copilot-posteingang); [skill-sprinters](https://skill-sprinters.de/blog/news/datev-ki-2026-copilot-einspruchsgenerator/)
- E-invoicing: the DATEV E-Rechnung platform is part of the TRAFFIQX network, made up of 8 independent providers (e.g. DATEV, Bundesdruckerei, Ricoh) with about 130,000 customers. — [DATEV E-Rechnungsplattform](https://e-rechnungsplattform.datev.de/)
- DATEV Rechnungsdatenservice 1.0/2.0 transfers structured invoice data and documents from Marktplatz-partner software into DATEV Unternehmen online. — [DATEV Schnittstellen-Anbieter](https://www.datev.de/web/de/marktplatz/datev-schnittstellen-anbieter); [erp-4-business](https://erp-4-business.de/erp-datev-schnittstelle-vergleich)

### Inferences
- DATEV's AI is largely an incremental "booking suggestion" layer and a firm-facing copilot. It is not an SME-facing AI-native ledger. Pennylane's differentiation would be an end-to-end real-time SME plus firm workflow, rather than AI per se.
- The e-invoicing mandate shifts value to whoever captures the structured invoice first. If SMEs receive and issue e-invoices in a non-DATEV tool, DATEV must pull data via its interfaces.

### Gaps
- No confirmed formal DATEV-Microsoft/LLM partnership announcement found.
- No usage numbers for the Copilot or for DATEV E-Rechnung found.

## 5. Lock-in mechanics, DATEV Marketplace, and integrate-vs-replace for Pennylane

### Takeaway
DATEV's lock-in rests on six things:
- the firm-side system of record
- the DATEV export format (EXTF/Buchungsstapel) as the lingua franca
- Unternehmen online as the firm-client exchange hub
- data services and APIs gated by partner status, with over 230 Marktplatz partners
- payroll
- cooperative economics

Newcomers are forced to integrate first. Pennylane currently cannot replace the full DATEV stack (no German payroll, ELSTER filing only announced) but raised €175m in January 2026 explicitly to challenge DATEV.

### Cited Findings
- DATEV distinguishes three interface families: file format (DATEV-Format export), DATEV-Datenservices (e.g. Rechnungsdatenservice, Belegbilderservice), and the DATEVconnect API (on-prem or "DATEVconnect online"). Per an older community answer, DATEVconnect online APIs are reserved for partners. — [rippling DATEV-Schnittstelle](https://www.rippling.com/de-DE/blog/datev-schnittstelle); [DATEV-Community](https://www.datev-community.de/t5/Unternehmen-online/Kosten-Datev-Online-als-Anbieter/td-p/163982)
- DATEV cites over 230 partners on the DATEV-Marktplatz. "DATEV Schnittstellen Anbieter" are explicitly NOT Marktplatz partners. — [DATEV "Zusammenarbeit mit Partnern"](https://www.datev.de/web/de/berufsgruppenuebergreifend/nachrichten/themen-im-fokus/datev-oekosystem/zusammenarbeit-mit-partnern); [DATEV Schnittstellen-Anbieter](https://www.datev.de/web/de/marktplatz/datev-schnittstellen-anbieter)
- Per a third-party guide, applying for a Marktplatz listing requires an implemented data service with at least 25 live customers; this is not official DATEV wording. — [maesn DATEV partnership guide](https://www.maesn.com/blog/datev-partnership-guide/)
- Pennylane:
  - raised €175m at a €3.5bn valuation (January 2026), explicitly to expand in Germany and challenge DATEV
  - go-to-market runs via Steuerberater who use it and recommend it to clients
  - Source: [klamm.de](https://www.klamm.de/news/175-millionen-euro-fuer-pennylane-milliardenbewertung-und-angriff-auf-datev-62N20260122070018.html)
- Pennylane's limits in Germany (vendor-comparison sites, August 2026):
  - no German payroll counterpart
  - full ELSTER integration for annual accounts and declarations only announced for 2026
  - "a firm can introduce Pennylane but not replace DATEV"
  - one source claims DATEV firms cannot process Pennylane natively, while Pennylane says it offers its own API-based firm integration
  - Source: [steuerboard DATEV vs Pennylane](https://steuerboard.com/vergleiche/datev-pennylane-vergleich); [docunest DATEV oder Pennylane](https://docunest.de/vergleich/datev-pennylane-vergleich)
- Some firms now market "no DATEV obligation" Pennylane-based advisory (vendor/firm self-promotion). — [bsteuern Pennylane](https://www.bsteuern.com/blog/steuerberater-fur-pennylane)

### Inferences
- Integrate-first is close to mandatory. Most SME clients' Steuerberater (80-90%+) sit on DATEV. Pennylane must deliver clean DATEV exports or data services into Unternehmen online/Rechnungswesen, and ideally a Marktplatz partnership, to be acceptable to firms.
- Replacement is realistic only for:
  - new or young firms
  - digital-first firms
  - the client-side bookkeeping layer, where Pennylane competes with Unternehmen online, Lexware Office and sevDesk
- Payroll and tax filing remain DATEV moats.
- Dependence on DATEV's partner gating is a strategic risk. DATEV controls API access and the Marktplatz criteria.

### Gaps
- Pennylane's DATEV Marktplatz status was not verified.
- Current DATEVconnect online access conditions and fees were not verified.

## 6. Other incumbents: size and positioning

### Takeaway
- Lexware Office (Haufe) is the clear SME online-accounting leader, with roughly 350k-450k+ customers (vendor and Wikipedia figures, unaudited).
- ADDISON is the strongest firm-software challenger, with about 6,000 tax advisors and 14,000 Mittelstand customers (vendor figure).
- Agenda, Stotax and Simba are niche firm-software players with no published shares.
- I found no data on SAP Business One's German SME share.

### Cited Findings
- Lexware Office (ex-lexoffice, renamed September 2024; the product is unchanged):
  - German Wikipedia: over 350,000 business customers in 2025, "market leader for online accounting software". Other sites claim over 450k Lexware Office customers and over 650k across all Lexware products.
  - Haufe claims "über eine Million Unternehmen" use Lexware Office or its predecessors.
  - Haufe Group revenue was €562m in FY2024/25. Wikipedia lists Lexware revenue of €232m for 2025/26, unverified.
  - Sources: [Wikipedia Lexware](https://de.wikipedia.org/wiki/Haufe.de); [geschaeftskonto.io](https://geschaeftskonto.io/lexware-office-test/); [the-playbook Lexware](https://www.the-playbook.de/de/firmen/lexware/)
- ADDISON (Wolters Kluwer):
  - vendor figure: 6,000 Steuerberater and 14,000 Mittelstand customers in Germany
  - markets itself explicitly as "Die Alternative zu DATEV"
  - offers ADDISON Online (web workplace) and ADDISON Direkt (client portal), alongside desktop/on-prem
  - Source: [Wolters Kluwer "Die Alternative zu DATEV"](https://www.wolterskluwer.com/de-de/solutions/steuern-rechnungswesen/alternative-zu-datev); [suitapp ADDISON](https://suitapp.de/software/addison/)
- Stotax Kanzlei (Stollfuß) is described by a Systemhaus guide as the "second-largest provider" in the segment, without figures. It offers a cloud link to clients. — [systemhaus.com](https://systemhaus.com/steuerberater-software); [Stotax Kanzlei PDF](https://www.stotax.de/media/4zchxs2a/stotax-kanzlei.pdf)
- Agenda PLUS is a full system for small and mid-sized firms; reviews say client communication and operational workflows need add-ons. Simba is positioned on AI-supported automated bookkeeping, Jahresabschluss and firm organisation. — [taxandbytes Agenda PLUS](https://www.taxandbytes.de/tools/kanzleisoftware-all-in-one/agenda-plus/alternativen); [taxandbytes Simba](https://www.taxandbytes.de/tools/kanzleisoftware-all-in-one/simba/alternativen)

### Inferences
- In the firm segment, DATEV's only scaled competitor is ADDISON, which is roughly 15% of DATEV's member count. Smaller players (Agenda, Stotax, Simba) are not credible destinations for mass DATEV defection.
- On the SME side, Lexware Office is the main incumbent for micro and small businesses and exports to DATEV. Pennylane's SME-side competition is Lexware Office, sevDesk and DATEV Unternehmen online.

### Gaps
- Agenda, Stotax and Simba customer counts were not found.
- SAP Business One's German SME footprint was not researched within the call budget.
- No independent market sizing of German SME accounting software was found.
- sevDesk was not covered (out of the assigned list).
