# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- **Principali:** recruiter, HR e hiring manager che valutano Jacopo Beghetto per ruoli in BI, Data Analytics e FP&A. Spesso arrivano da LinkedIn, molti da telefono, con pochi secondi per farsi un'idea.
- **Secondari:** contatti professionali e persone che seguono il suo percorso sportivo o i suoi progetti.

## Product Purpose

Sito personale di Jacopo Beghetto, Data & BI Analyst a Losanna. Presenta esperienza, formazione, progetti di lavoro e competenze; aggiunge progetti personali, sport e blog.

**Successo:** il recruiter capisce il profilo in pochi secondi e poi scrive dal form di contatto (Let's connect / Request my CV / Hire me) o lo raggiunge su LinkedIn.

## Positioning

Profilo reale e verificabile: ogni affermazione viene dal CV di Jacopo. Accanto al profilo professionale, pagine secondarie che mostrano iniziativa (app Rondelle) e costanza (gare di endurance).

## Operating Context

- Il recruiter apre il link da LinkedIn o da una candidatura, spesso su telefono, e legge Home → eventuale Contact.
- Il CV non si scarica: si chiede dal form (scelta di privacy).
- Tre lingue con selettore EN · IT · FR in ogni pagina.

## Capabilities and Constraints

- **Pagine:** Home (`/`), Projects (`/projects/`), Sport (`/sport/`), Blog (`/blog/`), Contact (`/contact/`); copie in `it/` e `fr/`.
- **Peso delle pagine:** la Home professionale è il centro; Projects, Sport e Blog sono secondarie e danno personalità.
- **Stack:** HTML statico + un solo `style.css` + poco JavaScript vanilla (`menu.js`, `theme.js`), GitHub Pages, nessun passo di build.
- **Vietato:** framework, nuove dipendenze, font esterni, CDN, analytics.
- **Terze parti ammesse:** solo il widget Buy Me a Coffee e il fornitore del form (Formdall) nelle pagine Contact.
- **Sicurezza:** ogni pagina ha una meta CSP con hash sha256 degli script inline; se uno script cambia, l'hash va aggiornato.
- **Tre lingue:** ogni modifica va nella pagina EN e nelle copie `it/` e `fr/`.
- **Temi:** chiaro e scuro (automatico o con il pulsante ☾/☀).

## Brand Commitments

- Nome: Jacopo Beghetto. Titolo: Data & BI Analyst · Lausanne, Switzerland.
- Tono: editoriale classico, calmo, semplice, sicuro.
- Note di lavoro e risposte in italiano.

## Evidence on Hand

- Testi di Home, Projects, Sport, Contact già online (`index.html`, `projects/`, `sport/`, `contact/`) e le loro copie `it/`, `fr/`.
- Progetto Rondelle (app macOS) con link a sito, download e codice in `projects/index.html`.
- Risultati delle gare in `sport/index.html`.
- **Fonte unica dei fatti:** il CV. Mai inventare o riformulare affermazioni, date, numeri. Nessuna testimonianza, cliente o metrica oltre a quelle già pubblicate.
- Nessuna foto o logo: non vanno inventati.

## Product Principles

1. Il profilo si capisce in pochi secondi, anche da telefono.
2. Ogni fatto viene dal CV, senza riformulare.
3. Il contatto (form o LinkedIn) è sempre a portata.
4. Le pagine secondarie aggiungono personalità senza togliere spazio al profilo.
5. Semplicità tecnica: nessuna dipendenza, nessun tracciamento.

## Accessibility & Inclusion

WCAG 2.2 AA in entrambi i temi: contrasto, uso da tastiera, testo leggibile su telefono, tre lingue con attributo `lang` corretto.
