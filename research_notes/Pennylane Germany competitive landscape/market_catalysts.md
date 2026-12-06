# Structural market catalysts ("why now") for accounting/finance software in Germany, 2025-2028

Status date: 2026-12-06. Method note: most findings come from search-result extracts. Direct page fetches were blocked for several hosts (ihk.de, sage.com), so treat the numbers below as "reported by", not as checked against the full documents. Where sources conflict, both are noted.

## Q1. What exact dates and thresholds does the e-invoicing mandate set, and how ready are SMEs?

### Takeaway
The Wachstumschancengesetz timeline still stands as of Dec 2026. Every domestic B2B business has had to be able to receive e-invoices since 1 Jan 2025. Businesses with more than €800k prior-year turnover must issue them from 1 Jan 2027, and everyone else from 1 Jan 2028. Trade associations, led by the skilled crafts, lobbied in mid-2026 to push the 2027 date back to 2028. The BMF has said it does not support a delay, and no postponement has been legislated. Readiness surveys from 2026 find only about 6-10% of companies fully ready, so demand for issuing tools should peak around Q4 2026 to 2027, followed by a second, SME-heavy wave in 2027-2028.

### Cited Findings
**Dates and thresholds**
- Receiving obligation: domestic B2B businesses must have been able to receive e-invoices since 1 Jan 2025. — [IHK Gera (via search)](https://www.ihk.de/gera/recht-und-steuern/aktuelles-rechtundsteuern/naechste-stufe-der-e-rechnung-7216566); [BMF FAQ](https://www.bundesfinanzministerium.de/Content/DE/FAQ/e-rechnung.htm)
- Issuing obligation: for companies with prior-year turnover above €800,000, the transition period for issuing ends 31 Dec 2026, so the obligation starts 1 Jan 2027. Companies at or below €800,000 may use the transition rules until the end of 2027, so their obligation starts 1 Jan 2028. — [IHK Stuttgart](https://www.ihk.de/stuttgart/fuer-unternehmen/recht-und-steuern/steuerrecht/steuermeldungen/e-rechnungen-5864496); [Ebner Stolz](https://www.ebnerstolz.de/de/unser-angebot/leistungen/steuerberatung/umsatzsteuer/e-rechnung-ab-2027-116871.html); [borncity](https://borncity.com/news/e-rechnung-ab-2027-pflicht-zunaechst-fuer-firmen-ueber-800-000-euro-umsatz/)
- Exempt: small-amount invoices up to €250, invoices from Kleinunternehmer (small businesses under the VAT exemption) and travel tickets. — [IHK Gera (via search)](https://www.ihk.de/gera/recht-und-steuern/aktuelles-rechtundsteuern/naechste-stufe-der-e-rechnung-7216566)
- Formats: structured formats compliant with EN 16931, i.e. XRechnung or ZUGFeRD (from v2.0.1, excluding the MINIMUM/BASIC-WL profiles). The receiving duty applies to all domestic businesses. — [Lexware](https://www.lexware.de/wissen/buchhaltung-finanzen/buchhaltungssoftware-vergleich/); [BMF FAQ](https://www.bundesfinanzministerium.de/Content/DE/FAQ/e-rechnung.htm). The detail on ZUGFeRD profiles comes from the BMF letter of 15 Oct 2024 (known context; I did not fetch it for this note).
- Penalties: Sage reports fines of up to €5,000 and risks to input-VAT deduction. — [Sage (via search)](https://www.sage.com/de-de/blog/e-rechnung-pflicht-2027/). The third BMF letter states that issuing an "other" (non-e-) invoice despite the obligation is not an administrative offence. — [Ebner Stolz](https://www.ebnerstolz.de/de/unser-angebot/leistungen/steuerberatung/umsatzsteuer/drittes-bmf-schreiben-e-rechnung-114492.html). These two points partly conflict. The live risk is input-VAT deduction, not fines.

**BMF guidance letters**
- 1st letter: 15 Oct 2024, the base application letter. — [PwC newsletter](https://newsletter.pwc.de/umsatzsteuer/nl0029-2024-10-29/bmf-e-rechnung); [EY](https://www.ey.com/de_de/steuernachrichten/e-rechnung-finales-anwendungsschreiben)
- 2nd letter: 15 Oct 2025, mainly on format requirements and validation, including the distinction between format errors and business-rule errors. — [IHK Köln](https://www.ihk.de/koeln/hauptnavigation/recht-steuern/steuern/bmf-schreiben-zur-e-rechnung-vom-15-10-2025-6774012); [iww](https://www.iww.de/mbp/steuern-und-bilanzierung-aktuell/umsatzsteuer-elektronische-rechnungen-bmf-veroeffentlicht-ein-zweites-schreiben-f171379)
- 3rd letter: 15 Oct 2026. It supplements the earlier letters rather than replacing them, and covers mandatory invoice details and service descriptions in the structured data set, corrections, and relief for construction. EY reports a non-objection rule: e-invoices issued up to 31 Dec 2026 that meet the 2024/2025 requirements but not the new extra requirements will not be challenged. — [PwC blog](https://blogs.pwc.de/de/steuern-und-recht/article/257709/drittes-schreiben-des-bundesfinanzministeriums-zur-elektronischen-rechnung/); [EY](https://www.ey.com/de_de/technical/steuernachrichten/e-rechnung-bmf-mit-weiterem-anwendungsschreiben); [DIHK](https://www.dihk.de/de/newsroom/drittes-bmf-schreiben-zur-e-rechnung-188996); [Ebner Stolz](https://www.ebnerstolz.de/de/unser-angebot/leistungen/steuerberatung/umsatzsteuer/drittes-bmf-schreiben-e-rechnung-114492.html)

**Postponement debate (2026)**
- ZDH (crafts association) and others, e.g. Baden-Württembergischer Handwerkstag, asked for a "targeted postponement" of the 2027 issuing obligation to 1 Jan 2028. ZDH argues this would prepare the ground for a working reporting system from 1 Jul 2030. — [ZDH](https://www.zdh.de/themen-und-positionen/zdh-positionen/zdh-kompakt/verschiebung-der-e-rechnungspflicht-auf-den-1-januar-2028/); [Lobbyregister RV0027321](https://www.lobbyregister.bundestag.de/media/0c/38/817936/Lobbyregister-Regelungsvorhaben-Detailansicht-RV0027321-2026-07-22_11-32-48.pdf)
- In a reply to Deutsche Kreditwirtschaft, the BMF said it does not support a postponement (reported by Ebner Stolz, 4 Dec 2026). Ecosio: "a postponement is currently not expected." — [Ebner Stolz](https://www.ebnerstolz.de/de/unser-angebot/leistungen/steuerberatung/umsatzsteuer/e-rechnung-ab-2027-116871.html); [ecosio](https://ecosio.com/de/blog/e-rechnungspflicht-2027-digitales-meldesystem/)

**Real-time reporting and ViDA**
- Under ViDA (adopted by the EU in March 2025), Germany must introduce digital reporting for intra-EU transactions, based on e-invoices and replacing the Zusammenfassende Meldung (EC Sales List), by 1 Jul 2030. One BDI Lobbyregister entry says 1 Jun 2030, a one-month discrepancy. — [Lobbyregister BDI RV0019912](https://www.lobbyregister.bundestag.de/media/37/da/758624/Lobbyregister-Regelungsvorhaben-Detailansicht-RV0019912-2026-06-15_12-42-37.pdf); [IHK München](https://www.ihk-muenchen.de/ratgeber/steuern/umsatzsteuer/vat-in-the-digital-age/); [TrueCommerce](https://www.truecommerce.com/de/blog/vida-anforderungen-an-die-e-rechnungsstellung/)
- Germany has not fixed the design or start date of a national domestic reporting system. BMF FAQ: the government will propose the legal changes "in due course". In June 2026 the Verband elektronische Rechnung (VeR) published a strategy paper on a German reporting system. — [BMF FAQ](https://www.bundesfinanzministerium.de/Content/DE/FAQ/e-rechnung.htm); [ecosio](https://ecosio.com/de/blog/e-rechnungspflicht-2027-digitales-meldesystem/); [Thomson Reuters](https://europe.thomsonreuters.com/de/blog/vida-readiness-deutschland)
- At Sage's 2026 E-Rechnungsgipfel, 69% of respondents said they lacked information on the coming reporting system, and 81% said Germany is not adequately prepared for the e-invoice obligation. — [Sage (via search)](https://www.sage.com/de-de/blog/e-rechnung-pflicht-2027/)

**Readiness**
- Bitkom, Dec 2024 (1,103 companies with 20+ employees): only 45% could receive e-invoices just before the 2025 receiving obligation; 55% already sent some e-invoices; 58% said their accounting/finance/controlling processes are largely or fully digitalised. — [Bitkom](https://www.bitkom.org/Presse/Presseinformation/Weniger-als-die-Haelfte-deutscher-Unternehmen-empfaengt-E-Rechnungen)
- RSM Ebner Stolz, 2026 (about 870 webinar participants, not representative): 90% have no fully working solution; only 10% are fully prepared. — [Ebner Stolz](https://www.ebnerstolz.de/de/news/handlungsbedarf-e-rechnung-bei-mehrheit-der-unternehmen-109084.html); [boerse-express](https://www.boerse-express.com/news/articles/e-rechnung-90-der-unternehmen-nicht-vorbereitet-auf-2027-926530)
- Quadient, April 2026 (300 German companies): 75% think their invoice processes are digitalised, but only 6% meet all requirements. — [Quadient](https://www.quadient.com/de-de/blog/e-rechnung-ab-2027-sind-deutsche-unternehmen-wirklich-bereit)
- Händlerbund: among unprepared companies, 36% name technical implementation as the biggest hurdle and 29% are unsure about the legal requirements. — [Händlerbund](https://ohn.haendlerbund.de/themen/payment-finance/e-rechnungspflicht-2027-viele-unternehmen-schlafen-noch)
- ZDH survey of 1,926 craft businesses (Jan/Feb 2026): receiving and sending e-invoices does not yet run smoothly. — [ZDH](https://www.zdh.de/ueber-uns/fachbereich-steuern-und-finanzen/umsatzsteuer/umfrageergebnisse-e-rechnung/)
- Candis published a 2026 study on e-invoice data and errors ahead of 2027 (details not retrieved). — [Candis](https://www.candis.io/blog/e-rechnungspflicht-2027-studie)

### Inferences
- From 2025 the mandate turns every incoming B2B invoice into structured data, and from 2027-2028 every outgoing one. That removes the OCR/paper-scanning step that tools like DATEV Unternehmen online were built around. It favours software that reads XML natively, validates it, matches it, and pre-posts it into the ledger.
- The €800k threshold splits the market into two waves. Larger SMEs, mostly with ERP or DATEV-connected tools, buy in 2026-27. Micro/small businesses and the self-employed (excluding Kleinunternehmer) must issue from 2028. That second, larger, more price-sensitive wave is the natural target for SaaS bundles of invoicing, accounting and accountant collaboration.
- ViDA/national reporting (around 2030) is a second forcing function. Vendors that position now as "reporting-ready" can sell continuity.
- The BMF's repeated non-objection and clarification letters lower the penalty risk and could slow urgency among micro-businesses. Input-VAT risk on the receiving side is the commercially relevant lever.

### Gaps
- Could not confirm whether the Bundestag formally rejected the 2028 postponement request; the evidence is only that the BMF does not support it (Dec 2026).
- No representative survey found specifically on micro/small businesses' readiness for 2028 issuing.
- Did not read the full texts of the BMF letters (fetches blocked).

## Q2. How severe is the Steuerberater shortage, and how is it changing firms' buying behaviour?

### Takeaway
The profession is flat in headcount: about 89.5k Steuerberater, about 106k chamber members, and about 54k practices. It is also old: average age about 54, and about 30% over 60. Staffing is the real bottleneck. Sole practices fill only about 40% of open positions, and most firms report being affected by the skills shortage. This drives succession sales, consolidation and automation spend, and GenAI use has risen quickly (DATEV: 9% regular use in 2024, 25% in 2025, about half in 2026). A significant regulatory twist: in 2026 Germany tightened the ban on non-professional ownership of tax firms (Fremdbesitzverbot), which constrains PE roll-ups.

### Cited Findings
**Headcount and demographics (BStBK)**
- Berufsstatistik 2024 (as of 1 Jan 2025): 104,845 chamber members, including 88,995 Steuerberater; members fell 1.0% (-1,051) year on year. — [DATEV magazin](https://www.datev-magazin.de/nachrichten-steuern-recht/steuern/bstbk-veroeffentlicht-berufsstatistik-2024-139035); [BStBK Berufsstatistik 2024 PDF](https://www.stbk-nuernberg.de/images/Kammer/Mitglieder/BStBK_Berufsstatistik_2024.pdf)
- Berufsstatistik 2025 (mostly as of 1 Jan 2026): 105,953 members (+1.1%), including 89,549 Steuerberater (+0.6%); women 39.3%, a record. — [iww/NWB](https://www.iww.de/kp/kurz-informiert/berufsstatistik-bundessteuerberaterkammer-veroeffentlicht-die-zahlen-fuer-2025-n173637); [NWB](https://datenbank.nwb.de/Dokument/1092593)
- Practice structure (2025 statistics, secondary blog source): 53,932 practices, including 15,232 recognised professional companies (Berufsgesellschaften). — [tailride blog (secondary)](https://tailride.so/de/blog/statistiken-buchhaltungsbranche-deutschland-2026)
- Age: average age of professionals 53.6 (2024 statistics); 30.7% of Steuerberater are over 60 (DATEV citing BStBK). CMS: "almost a third are older than 60, average age about 54." — [search extract of BStBK 2024](https://www.stbk-nuernberg.de/images/Kammer/Mitglieder/BStBK_Berufsstatistik_2024.pdf); [DATEV](https://www.datev.de/students/mod/resource/view.php?id=799); [CMS](https://cms.law/de/deu/legal-updates/private-equity-in-der-steuerberatung-chancen-trotz-fremdbesitzverbot)

**Shortage**
- BStBK STAX 2024: sole practices filled only about 40% of open positions and professional companies about 70%, usually for lack of applicants or suitable applicants. — [STAX 2024 special analysis](https://www.stbk-nuernberg.de/images/Kammer/Mitglieder/STAX_2024_Sonderauswertung_Digitalisierung_Fachkraefte.pdf)
- DATEV Seismograf 2025 (504 firms, June 2025): 73% feel partly, strongly or very strongly affected by the skills shortage, a slightly lower burden than in 2024. — [DATEV Seismograf](https://www.datev.de/web/de/berufsgruppenuebergreifend/ueber-datev/das-unternehmen/datev-studien/datev-seismograf); [DATEV press 2025](https://www.datev.de/web/de/berufsgruppenuebergreifend/presse/presseinformationen/meldungen-2025/ueberwiegend-neutrale-geschaeftsprognosen-fuer-den-mittelstand)
- DATEV 2026 survey: the skills shortage fell to third place among risks, cited by 65%. — [DATEV 2026](https://www.datev.de/web/de/berufsgruppenuebergreifend/presse/presseinformationen/meldungen-2026/buerokratie-und-energiekosten-hemmen-den-mittelstand)
- DATEV: "tax advisors are increasingly turning away new clients because they lack resources." — [DATEV Kanzleimarketing PDF](https://www.datev.de/content/dam/markenassets/themen-und-produktgruppen/neu--nichtmitglieder/Kanzleimarketing.pdf)

**Consolidation and PE**
- ETL group (Essen) has more than 1,000 tax practices in Germany and Europe; a US PE investor participated in its financing. Buy-and-build around a central practice is the dominant PE model. — [CMS](https://cms.law/de/deu/legal-updates/private-equity-in-der-steuerberatung-chancen-trotz-fremdbesitzverbot); [Börsen-Zeitung](https://www.boersen-zeitung.de/meinung-analyse/private-equity-kommt-durch-die-hintertuer-ins-steuerberatungsgeschaeft)
- Ecovis survey of about 1,500 Steuerberater: many see more risks than opportunities in financial-investor participation. — [Börsen-Zeitung](https://www.boersen-zeitung.de/unternehmen-branchen/steuerberater-sehen-private-equity-skeptisch)
- Tightened Fremdbesitzverbot: according to CMS, the law amending the professional rules was promulgated on 2 Jul 2026 and mostly took effect on 1 Sep 2026. Börsen-Zeitung: PE holdings in tax firms "face the end"; investors are seeking a "Plan B" such as conversions. Whether existing structures are grandfathered is reported inconsistently. — [CMS](https://cms.law/de/deu/legal-updates/private-equity-in-der-steuerberatung-chancen-trotz-fremdbesitzverbot); [Börsen-Zeitung: Finanzausschuss schärft Fremdbesitzverbot](https://www.boersen-zeitung.de/unternehmen-branchen/finanzausschuss-schaerft-fremdbesitzverbot-fuer-steuerberater); [Börsen-Zeitung: Plan B](https://www.boersen-zeitung.de/meinung-analyse/private-equity-sucht-plan-b-fuer-investments-in-steuerberater); [Taylor Wessing, Apr 2026](https://www.taylorwessing.com/de/insights-and-events/insights/2026/04/investoren-im-steuerberatungsmarkt)
- Consolidation is expected to continue in other legal structures, with investment in technology-driven services. The driver is succession. — [CMS](https://cms.law/de/deu/legal-updates/private-equity-in-der-steuerberatung-chancen-trotz-fremdbesitzverbot); [iww: Konsolidierungswelle](https://www.iww.de/kp/kanzleifuehrung/praxisnachfolge-was-die-konsolidierungswelle-fuer-praxisinhaber-bedeutet-f176786)

**DATEV as incumbent**
- DATEV eG 2025 revenue: about €1.65bn (+9.0%); operating result €132.3m (2024: €92.8m). H1 2026 revenue €881.0m (H1 2025: €810.2m). Revenue from AI-enabled products almost tripled. — [DATEV press 2026](https://www.datev.de/web/de/berufsgruppenuebergreifend/presse/presseinformationen/meldungen-2026/datev-steigert-umsatz-und-kundenbasis); [DATEV Cloud press](https://www.datev.de/web/de/berufsgruppenuebergreifend/presse/presseinformationen/meldungen-2026/datev-mit-cloud-angeboten-weiter-auf-wachstumskurs); [Handwerksblatt](https://www.handwerksblatt.de/betriebsfuehrung/datev-waechst-cloud-services-und-ki-fuer-rechnungswesen-und-personal)
- DATEV had 40,176 members and 9,015 employees (as of 30 Jun 2026). Customers: more than 850k in mid-2025, and "for the first time one million" per the 2026 annual press conference. More than 15m employees' payrolls run through DATEV systems (July 2025). Member counts differ slightly by source (40,293 / 40,559). — [DATEV press](https://www.datev.de/web/de/berufsgruppenuebergreifend/presse/presseinformationen/meldungen-2026/datev-mit-cloud-angeboten-weiter-auf-wachstumskurs); [DATEV JPK 2026](https://www.datev.de/web/de/berufsgruppenuebergreifend/presse)

### Inferences
- Flat headcount, an ageing workforce (about 30% over 60, so heavy retirement through 2030) and about 60% of sole-practice vacancies unfilled mean capacity per client is falling. Firms are rationing clients and favouring those who deliver clean, digital data. That creates pull for SME-side tools that produce pre-categorised, e-invoice-native bookkeeping, and for firm-side automation that removes manual Belegbuchung (document-by-document booking).
- The 2026 Fremdbesitzverbot tightening probably slows the classic PE buy-and-build model. Consolidators may instead grow through professional-owned groups (ETL- or Ecovis-type networks), which keeps buying decisions in larger, professionally managed groups that standardise tooling. Fewer, larger buyers can speed up switching but raise the cost of each sale.
- DATEV's 9% growth and the near-tripling of AI-product revenue show firms are spending more on automation. The incumbent captures much of it, so challengers must interoperate with DATEV (DATEV export/DATEVconnect) rather than replace it outright.

### Gaps
- Average age from the 2025 BStBK statistics not retrieved.
- No reliable count of the Steuerfachangestellte (tax clerk) shortage or of DStV figures on clients turned away.
- No complete list of 2025-2026 transactions by Kanzlei platforms (e.g. investors behind ETL, Ecovis, and other PE-backed groups) found. Could not verify grandfathering under the 2026 law.

## Q3. How digital are German SMEs' finance processes?

### Takeaway
Finance digitalisation is partial and has stalled. Among companies with 20+ employees, 58% say finance processes are largely digital, yet 91% still use paper binders in accounting. KfW's 2025 report (published April 2026) shows the share of SMEs completing digitalisation projects fell to 30%, back to pre-Covid levels. Micro-businesses, which are most SMEs, lag the most. The e-invoice mandate is effectively forcing a digitalisation step that SMEs did not take voluntarily.

### Cited Findings
- Bitkom 2025 (602 companies with 20+ employees, Mar-Apr 2025): 72% use less paper than five years ago, but paper binders remain in accounting/controlling at 91% of companies. 17% use AI to detect errors in accounting. — [Bitkom](https://www.bitkom.org/Presse/Presseinformation/Deutsche-Bueros-Abschied-Papier-Aktenordner)
- Bitkom Dec 2024: 58% have largely or fully digitalised accounting/finance/controlling; 45% could receive e-invoices; 55% send e-invoices. — [Bitkom](https://www.bitkom.org/Presse/Presseinformation/Weniger-als-die-Haelfte-deutscher-Unternehmen-empfaengt-E-Rechnungen)
- Earlier Bitkom study: 8% of companies with 20+ employees still issue invoices only on paper, down from 14% five years earlier. — [Bitkom: E-Rechnungen auf Vormarsch](https://www.bitkom.org/Presse/Presseinformation/E-Rechnungen-auf-Vormarsch)
- KfW Digitalisierungsbericht Mittelstand 2025 (published 23 Apr 2026): the share of SMEs with completed digitalisation projects fell 5 points to 30%, the pre-Covid level. — [KfW press 23.04.2026](https://www.kfw.de/%C3%9Cber-die-KfW/Newsroom/Aktuelles/Pressemitteilungen-Details_890944.html); [KfW report 2025](https://www.kfw.de/PDF/Download-Center/Konzernthemen/Research/PDF-Dokumente-Digitalisierungsbericht-Mittelstand/KfW-Digitalisierungsbericht-2025.pdf)
- SME digitalisation spending in 2024 was €23.8bn, or €20.0bn excluding firms without completed projects. Spending is concentrated in larger SMEs (50+ employees: 41% share, up from 37% in 2016). Micro firms with fewer than 5 employees make up 73% of SMEs with digitalisation projects. — [KfW Digitalisierungsbericht 2025](https://www.kfw.de/PDF/Download-Center/Konzernthemen/Research/PDF-Dokumente-Digitalisierungsbericht-Mittelstand/KfW-Digitalisierungsbericht-2025.pdf); [KfW press 12.03.2025](https://www.kfw.de/Über-die-KfW/Newsroom/Aktuelles/Pressemitteilungen-Details_842112.html)
- KfW Research also published Fokus papers in 2026 on AI in the Mittelstand (Nr. 554, Jul 2026) and on digitalisation financing (Nr. 553); contents not retrieved. — [KfW Fokus 554](https://www.kfw.de/PDF/Download-Center/Konzernthemen/Research/PDF-Dokumente-Fokus-Volkswirtschaft/Fokus-2026/Fokus-Nr.-554-Juli-2026-KI_Mittelstand.pdf)

### Inferences
- Paper binders are still the norm in accounting (91%), even in companies with 20+ employees, and small firms are less digital. The Pendelordner model (paper folders shuttled between client and tax adviser) remains a large installed base to convert. The 2025-2028 e-invoice wave forces that change on the invoice side.
- Falling voluntary digitalisation investment (KfW) means growth will come from compliance-driven purchases, which favour vendors that bundle compliance (e-invoicing, GoBD archiving, DATEV handoff) with a clear time-saving story.

### Gaps
- No representative figure found for the share of micro/small businesses still using the Pendelordner with their tax adviser. DATEV figures on Unternehmen online / digital document-exchange penetration not retrieved.

## Q4. AI adoption in German accounting firms

### Takeaway
GenAI use in German tax firms is rising fast from a low base. DATEV surveys show regular use going from 9% (2024) to 25% (2025) to about half of firms (2026). Other surveys put everyday use as low as about 18%. Governance trails adoption: about half of firms lack a written AI policy.

### Cited Findings
- DATEV Seismograf 2025: 25% of firms use GenAI regularly, up from 9% in 2024. — [DATEV Seismograf](https://www.datev.de/web/de/berufsgruppenuebergreifend/ueber-datev/das-unternehmen/datev-studien/datev-seismograf); search extract via [drweb](https://www.drweb.de/ki-steuerkanzlei/)
- DATEV Digitalisierungsumfrage 2026: "a good half" of firms use AI regularly. A secondary source reports 50% of 607 firms (2025: 32%), plus 34% who have tried it; the original study is not clearly named. — [DATEV press 2026](https://www.datev.de/web/de/berufsgruppenuebergreifend/presse/presseinformationen/meldungen-2026/datev-mit-cloud-angeboten-weiter-auf-wachstumskurs); [drweb](https://www.drweb.de/ki-steuerkanzlei/). The two DATEV-related series (25% in 2025 vs 32% in 2025) differ; they likely use different definitions.
- awicontax Zukunftskompass 2026: about 71% see AI as a key future technology, but only about 18% use it day to day. — via [drweb](https://www.drweb.de/ki-steuerkanzlei/)
- Wolters Kluwer Future Ready Accountant: only 48% of German respondents have a binding written AI policy. — via [drweb](https://www.drweb.de/ki-steuerkanzlei/)
- BStBK published an AI FAQ for firms (March 2026) on professional-law and confidentiality questions. DStV published guidance on "AI agents – from chatbot to digital clerk". — [iww on BStBK FAQ](https://www.iww.de/bbp/unternehmensberatung/einsatz-von-ki-faq-katalog-der-bundessteuerberaterkammer-gibt-antworten-zum-einsatz-von-ki-in-steuerberatenden-kanzleien-f172594); [BStBK FAQ KI](https://www.bstbk.de/downloads/bstbk/digitalisierung/BStBK_FAQ-KI_end.pdf); [DStV](https://www.dstv.de/download-pool/artikel-ki-agenten-vom-chatbot-zum-digitalen-sachbearbeiter-was-ki-agenten-fuer-steuerkanzleien-bedeuten)
- Corporate tax departments (not firms), per KPMG May 2026: 71% already use AI tools and 19% are preparing to. — [KPMG](https://kpmg.com/de/de/medien/pressemitteilungen/2026/05/steuerabteilungen-setzen-verstaerkt-auf-kuenstliche-intelligenz.html)
- In SME accounting, 17% of companies with 20+ employees use AI for error detection (Bitkom 2025). — [Bitkom](https://www.bitkom.org/Presse/Presseinformation/Deutsche-Bueros-Abschied-Papier-Aktenordner)

### Inferences
- AI went from early to mainstream in firms over 2024-2026, and the near-tripling of DATEV's AI-product revenue confirms willingness to pay. Professional-law guidance (BStBK FAQ) lowers the adoption barrier, but confidentiality (§ 57 StBerG, § 203 StGB) and data-residency requirements give an edge to EU-hosted vendors with clear processing agreements.
- Structured e-invoice data plus AI agents makes a high degree of automatic posting realistic. That is the core value proposition against labour scarcity.

### Gaps
- Original DATEV 2026 survey methodology and exact percentage not retrieved. No reliable data on measured time savings in German firms.

## Q5. Other regulatory items (GoBD, E-Bilanz, Kassengesetz, ViDA, BEG IV, DATEV-related)

### Takeaway
Several smaller rules reinforce the e-invoice shift. The GoBD were amended in July 2025: for e-invoices, the XML file is now the record to archive. BEG IV cut retention for accounting vouchers from 10 to 8 years from 2025. Electronic cash registers had to be registered via ELSTER by 31 Jul 2025. E-Bilanz taxonomy 6.9 applies. ViDA brings transaction reporting around 2030.

### Cited Findings
- GoBD second amendment: BMF letter of 14 Jul 2025, applicable immediately, triggered by mandatory B2B e-invoicing. The structured XML of an e-invoice satisfies the retention duty. For hybrid formats such as ZUGFeRD, the PDF part need only be kept if it contains additional tax-relevant information. — [KPMG](https://kpmg.com/de/de/themen/2025/07/bmf-gobd-zweite-aenderung.html); [EY](https://www.ey.com/de_de/technical/steuernachrichten/konkretisierung-der-gobd-mit-blick-auf-e-rechnungen); [DATEV](https://www.datev.de/web/de/nachrichten/gesetzliche-themen/gobd/aenderungen-der-gobd-vom-14-juli-2025/)
- BMF letter of 15 Oct 2025: the structured data set must be stored unaltered and audit-proof. Storage outside a GoBD-compliant system is not automatically a breach of § 14b UStG if the invoice stays complete and unchanged. — [search extract; IHK Köln](https://www.ihk.de/koeln/hauptnavigation/recht-steuern/steuern/bmf-schreiben-zur-e-rechnung-vom-15-10-2025-6774012)
- BEG IV (Viertes Bürokratieentlastungsgesetz): retention for Buchungsbelege (accounting vouchers) cut from 10 to 8 years in commercial and tax law, effective 1 Jan 2025, for all documents whose period had not expired by then. Banks, insurers and securities institutions keep 10 years (transitional rule in the EGAO). Annual accounts, balance sheets and inventories stay at 10 years. One source (drweb) gives the start as 2026, which conflicts with the others. — [Haufe](https://www.haufe.de/steuern/gesetzgebung-politik/viertes-buerokratieentlastungsgesetz_168_613390.html); [iww](https://www.iww.de/pfb/steuern-und-recht-aktuell/abgabenordnung-verkuerzung-der-aufbewahrungsfrist-fuer-buchungsbelege-n163275); [EY](https://www.ey.com/de_de/technical/steuernachrichten/laengere-aufbewahrungsfristen-bei-banken-versicherungen-und-wertpapierinstituten); [drweb](https://www.drweb.de/aufbewahrungsfristen-2026-was-endlich-in-den-schredder-darf/)
- Kassengesetz / § 146a AO registration duty: electronic recording systems (cash registers with TSE) bought before 1 Jul 2025 had to be registered with the tax office via "Mein ELSTER" or the ERiC interface by 31 Jul 2025. Systems acquired later must be registered within one month. The non-objection rule for taxi meters ended 31 Dec 2025. — [IHK Bonn](https://ihk-bonn.de/recht-und-steuern/steuern/informationen-zur-praxis/meldepflicht-fuer-elektronische-kassensysteme-und-zertifizierte-technische-sicherheitseinrichtungen-tse-ab-juli-2025); [Handwerksblatt](https://www.handwerksblatt.de/die-handwerkskammern-in-deutschland/hwk-trier/themen-specials/registrierkassen-worauf-muessen-haendler-achten/meldepflicht-fuer-kassensysteme-deadline-31-juli-2025); [steuertipps](https://www.steuertipps.de/selbststaendigkeit/meldepflicht-fuer-registrierkassen-ab-2025-was-unternehmer-wissen-muessen)
- E-Bilanz: the BMF published taxonomy 6.9 (letter of 1 Apr 2025). — [KPMG (headline via search)](https://kpmg.com/de/de/themen/2025/07/bmf-gobd-zweite-aenderung.html)
- ViDA: see Q1. EU reporting for intra-EU B2B takes effect 1 Jul 2030, with the national reporting design still open.
- DATEV forcing functions: DATEV's market position (more than 40k member firms, about 1m customers) means any SME tool must deliver DATEV-format exports or connect via DATEV interfaces. DATEV itself is pushing its cloud offering ("DATEV mit Cloud-Angeboten weiter auf Wachstumskurs", 2026). — [DATEV press](https://www.datev.de/web/de/berufsgruppenuebergreifend/presse/presseinformationen/meldungen-2026/datev-mit-cloud-angeboten-weiter-auf-wachstumskurs)

### Inferences
- The GoBD change (XML as the record) and the 8-year retention cut make digital-only archiving the simpler path and lower the cost of leaving paper. Together with the e-invoice dates, the 2025-2028 period is one continuous compliance-driven upgrade cycle.

### Gaps
- Did not verify announced end-of-support or migration deadlines for DATEV on-premise products (e.g. a push from the desktop software DATEV Kanzlei-Rechnungswesen to cloud). No sourced DATEV product sunset date found.
- E-Bilanz taxonomy 6.9 details and any 2026 taxonomy (7.0) not retrieved.

## Q6. Addressable market size

### Takeaway
About 3.1-3.2m SMEs (over 99% of companies) and about 3.13m VAT-registered businesses, served by about 54k tax practices (about 89.5k Steuerberater). Total SME digitalisation spend is about €20-24bn a year (2024). No credible public figure for German accounting-software spend was found. DATEV's revenue (about €1.65bn in 2025) is the best observable anchor for the firm-side market, plus Lexware with more than 600k customers on the SME side.

### Cited Findings
- About 3.21m SMEs in 2024, over 99% of all companies (Statista citing IfM-type data); IfM: SMEs generated about €2.8tn in turnover in 2024. — [Statista KMU](https://de.statista.com/themen/4137/e-commerce-worldwide/); [idw / IfM Bonn](https://idw-online.de/de/news873949); [vergabeblog / IfM Bonn](https://vergabeblog.de/2024-08-15/ifm-bonn-ueber-99-aller-unternehmen-der-privatwirtschaft-sind-kmu/)
- VAT-registered businesses: about 3.13m in 2024 (Statista, primary source not seen). — [Statista Unternehmenslandschaft](https://de.statista.com/themen/2452/unternehmenslandschaft-in-deutschland/)
- Tax practices: about 53,932 practices, including 15,232 Berufsgesellschaften (2025 statistics); 89,549 Steuerberater; 105,953 chamber members. — [tailride (secondary)](https://tailride.so/de/blog/statistiken-buchhaltungsbranche-deutschland-2026); [iww](https://www.iww.de/kp/kurz-informiert/berufsstatistik-bundessteuerberaterkammer-veroeffentlicht-die-zahlen-fuer-2025-n173637)
- DATEV eG: revenue about €1.65bn in 2025 (+9%); about 40k members; about 1m customers. — [DATEV](https://www.datev.de/web/de/berufsgruppenuebergreifend/presse/presseinformationen/meldungen-2026/datev-steigert-umsatz-und-kundenbasis)
- Lexware: more than 600,000 customers (company claim). — [Lexware facts](https://www.lexware.de/facts/lexware/)
- Competitive field named in a market overview: DATEV Unternehmen online (leader among tax-firm-linked tools), Lexware Office, sevDesk, BuchhaltungsButler, FastBill, Pennylane Deutschland, Holvi. — [drweb comparison](https://www.drweb.de/Buchhaltungssoftware-vergleich/)
- SME digitalisation spend: €23.8bn in 2024 (€20.0bn excluding firms without completed projects). — [KfW](https://www.kfw.de/PDF/Download-Center/Konzernthemen/Research/PDF-Dokumente-Digitalisierungsbericht-Mittelstand/KfW-Digitalisierungsbericht-2025.pdf)

### Inferences
- Rough illustrative sizing, not from a source: about 3.1m VAT-registered businesses × €300-1,000 a year average spend on accounting/invoicing software gives about €0.9-3bn a year for the SME side. That excludes Kleinunternehmer, who are exempt from issuing e-invoices but must still receive them. On top of that, firm-side software is anchored by DATEV's €1.65bn. Treat this as an assumption-based estimate to be checked with a proper market study.
- Each tax practice (about 54k) serves many SMEs, so it is a distribution channel. Accountant-led adoption (a Pennylane-style model) can reach SMEs through far fewer purchase decisions.

### Gaps
- Could not find a reliable public market-size figure (€) for German accounting software, or market shares for Lexware, sevDesk and others.
- Could not source the number of self-employed/freelancers in Germany (Destatis Mikrozensus) in this pass. Commonly cited at about 3.5-4m, but unverified here.
- No source found on the number of Kleinunternehmer (exempt from issuing e-invoices) after the 2025 reform of the small-business rules (raised to €25k prior-year / €100k current-year turnover; known context, not verified here).
