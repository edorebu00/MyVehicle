# Scansione notturna dei bug — MyVehicle

Data scan: 2026-12-31 (UTC), eseguita alle 01:20
Ambito: `web/` (esclusi `node_modules/`, `.next/`, `package-lock.json` e i file generati con l'intestazione "GENERATO DA").
Dallo scan del 30/12 `main` e' passato da `1a5e4d6` a `2849837` (PR #171). `git diff 1a5e4d6 origin/main` tocca solo
`web/lib/vehicleData.ts` (7 righe aggiunte, 3 modificate, solo dati di catalogo: KTM "990 Duke R" "947cc 128cv" dal 2025;
Triumph "Bonneville T40" "398cc 32cv" dal 2027; Ferrari "296 Speciale" e "296 Speciale A" "3.0 V6 Turbo Ibrida 880cv" dal 2025);
nessun altro file sotto `web/` o `supabase/` e' cambiato. Il diff e' stato letto per intero di persona: i quattro modelli sono stati aggiunti
anche alle liste dei modelli (KTM in `web/lib/vehicleData.ts:112`, Triumph in `:124`, Ferrari in `:162`), non compaiono altrove nel catalogo
(`catalogueSweep.ts` compreso) e nessuna chiave e' duplicata nei blocchi toccati; in ogni caso `getModels` deduplica con un `Set` (`:301`).
Unico rilievo: la voce Triumph "Bonneville T40" inizia nel 2027 (M60, stesso caso di M57-M59).
Il resto del codice resta quello verificato negli scan precedenti, per questo oggi non e' stata ripetuta la revisione completa con i sotto-agenti.
PR aperte al momento dello scan: #98 (`claude/worker-6-2026-10-10`), #96 (`claude/worker-4-2026-10-10`), #91 (`claude/worker-7-2026-10-07`), #68 (solo `supabase/`).
Le PR aperte dei lavoratori sono 3: per la regola sull'arretrato oggi non vengono creati task.
I numeri di riga dei rilievi precedenti si riferiscono al file del giorno in cui sono stati scritti.

Un problema nuovo, minore (M60). I rilievi M1-M59 restano aperti come descritti.

Ogni problema qui sotto e' stato verificato leggendo di persona il codice indicato.

## Bloccante

Nessun problema bloccante trovato.

## Importante

Nessun problema importante nuovo trovato.

## Minore

### M1 — Chat: il campo di testo non ha un limite di lunghezza, ma il server tronca a 4000 caratteri (invariato, in attesa per arretrato)
File: `web/components/ChatPanel.tsx:126-131`; limite lato server: `web/app/api/agent/chat/route.ts:35,134`
In pratica, se un utente incolla una domanda piu' lunga di 4000 caratteri, la bolla mostra tutto il testo, ma il server salva e
manda al modello solo i primi 4000. La risposta ignora la parte finale e, ricaricando la pagina, la domanda appare accorciata
senza spiegazione. I campi della ricerca e del veicolo hanno gia' `maxLength` (PR #94, #97); quello della chat no.
Proposta: esportare il limite da `web/lib/validation.ts` (come `MAX_QUERY_CHARS`), usarlo nella route e mettere `maxLength` sull'input della chat.

### M2 — Catalogo: anno di inizio di Jeep Avenger 4xe da confermare (invariato)
File: `web/lib/vehicleData.ts:1589`. E' un dato di catalogo (U15).

### M3 — Catalogo: nomi delle versioni Polestar scritti in due modi diversi (invariato)
File: `web/lib/vehicleData.ts:477-484`. Solo estetico (U15).

### M4 — Pagina documenti: filtro applicato dopo `.limit(50)` (invariato)
File: `web/app/(dashboard)/veicoli/[id]/documenti/page.tsx:29-38`. Rimandato finche' la PR #91 (stesso file) e' aperta.

### M5-M8 — Invariati (decisioni del proprietario, vedi U3-U6)
- Chat: il testo di riserva appare come una vera risposta (`web/components/ChatPanel.tsx`) = U6.
- Chat: una risposta vuota del modello principale non passa al modello di riserva (`web/app/api/agent/chat/route.ts:249`) = U5.
- API senza sessione: il middleware risponde con un messaggio in inglese (`web/middleware.ts`) = U3.
- Chat: dopo un invio dall'esito incerto la cronologia mostrata e' diversa da quella salvata = U4.

### M9 — Catalogo: Renault 5 Turbo 3E ha un anno di inizio successivo all'anno corrente (invariato)
File: `web/lib/vehicleData.ts:2301`; calcolo degli anni: `web/app/(dashboard)/veicoli/nuovo/page.tsx:63-71`
In pratica, scegliendo la versione "Turbo 3E Elettrica 555cv" (inizio 2027), il menu degli anni propone solo il 2026, cioe'
un anno precedente all'inizio indicato, perche' l'intervallo e' chiuso sull'anno corrente. E' un dato di catalogo da
confermare (U17), non un difetto del calcolo.
Proposta: confermare l'anno di inizio reale e, se e' 2027, decidere se tenere ora la versione in catalogo.

### M10 — Catalogo: anni di inizio da confermare per due nuove versioni (invariato)
File: `web/lib/vehicleData.ts:1599` (Jeep Wagoneer S, inizio 2026) e `:1897` (AMG GLC63 S E Performance, inizio 2024);
calcolo degli anni: `web/app/(dashboard)/veicoli/nuovo/page.tsx:63-71`
In pratica il menu degli anni parte da `yearFrom`: chi ha una Wagoneer S del 2024-2025 (anno modello 2024) o una GLC 63 S E
Performance del 2023 non trova il proprio anno. La C63 AMG con lo stesso motore (`:1866`) parte dal 2023.
Proposta: confermare gli anni di inizio reali (U18).

### M11 — Catalogo: potenze e struttura da confermare per due nuove versioni (invariato)
File: `web/lib/vehicleData.ts:552-555` (BYD Seal U DM-i), `:1599` (Jeep Wagoneer S)
In pratica "319cv" (Seal U DM-i AWD) e "600cv" (Wagoneer S) sembrano valori in hp anziche' in cavalli metrici come nel resto del
file (circa 324cv e 608cv). Inoltre la DM-i e' un modello a parte ("Seal U DM-i") accanto a "Seal U", cosi' chi sceglie "Seal U"
vede solo la versione elettrica. E' una scelta di catalogo.
Proposta: confermare potenze e collocazione della DM-i (U18).

### M12 — Catalogo: potenza della Jeep Recon e dati della nuova Lancia Gamma da confermare (invariato)
File: `web/lib/vehicleData.ts:1600` (Jeep Recon, "650cv"), `:1723-1729` (Lancia Gamma 2026)
In pratica "650cv" della Recon sembra il valore in hp (circa 659cv metrici), come gia' visto in M11 per la Wagoneer S. Le potenze
delle versioni Gamma 2026 (in particolare "HF Integrale Elettrica 375cv") sono da confermare sui dati ufficiali. Il modello Gamma
mescola la versione del 1976-1984 e quelle del 2026: il menu degli anni funziona per motorizzazione, quindi non e' un difetto.
Proposta: confermare le potenze (U18).

### M13 — Catalogo: generazioni vecchie e nuove sovrapposte sotto lo stesso modello (invariato)
File: `web/lib/vehicleData.ts:1022-1025` (iX3), `:2209-2215` (Macan), `:2261-2265` (Twingo), `:1902` (GLE)
In pratica le motorizzazioni della generazione precedente restano con `yearTo: null` accanto a quelle nuove: per una iX3 del 2026
il menu offre anche "286cv" (generazione precedente), per una Twingo 2026 compaiono "Elettrica 82cv" e "Elettrica 27,5 kWh 82cv"
quasi uguali, e "2.0 Turbo 265cv" della Macan arriva fino all'anno corrente. "AMG GLE63 S 4.0 V8 612cv" parte dal 2019, mentre la
GLS63 aggiunta insieme (stessa motorizzazione) parte dal 2020. La motorizzazione scelta finisce nel testo della ricerca IA.
Proposta: confermare gli anni di fine delle generazioni precedenti e l'anno di inizio della GLE63 S (U19).

### M14 — Catalogo: "ID. Polo" affiancata a "ID.2all" e "ID. Cross" con dati da confermare (invariato)
File: `web/lib/vehicleData.ts:216` (elenco modelli Volkswagen), `:2672-2682`
In pratica "ID.2all" (nome del prototipo da cui deriva la ID. Polo) resta nell'elenco senza motorizzazioni, accanto a "ID. Polo"
che ne ha quattro: la stessa auto puo' essere salvata con due nomi di modello. Le tre versioni di "ID. Cross" sono copie di quelle
della ID. Polo e i dati di produzione non sono ancora confermati. Togliere "ID.2all" cambierebbe l'elenco anche per i veicoli gia'
salvati con quel nome: e' una scelta del proprietario.
Proposta: decidere se togliere o rinominare "ID.2all" e confermare le versioni della ID. Cross (U19).

### M15 — Catalogo: anno di passaggio della Yaris Cross Hybrid 130 da confermare (invariato)
File: `web/lib/vehicleData.ts:2508-2511`; calcolo degli anni: `web/app/(dashboard)/veicoli/nuovo/page.tsx:63-71`
In pratica la versione "1.5 Hybrid 130cv" parte dal 2026 e la "116cv" finisce nel 2025: se la 130cv e' arrivata gia' con il
model year 2025 (fine 2024), chi ha una Yaris Cross 130cv del 2025 non trova il proprio anno. E' un dato di catalogo (U20).
Proposta: confermare l'anno di inizio reale della 130cv e, se serve, anticiparlo.

### M16 — Catalogo: GWM "Ora Funky Cat" e "Ora 03" sono la stessa auto, entrambe aperte fino a oggi (invariato)
File: `web/lib/vehicleData.ts:596-600` (nel file attuale)
In pratica "Ora 03" e' il nome con cui la Funky Cat e' venduta in Europa dal 2024, ma "Ora Funky Cat" resta con `yearTo: null`:
chi ha questa auto puo' salvarla con due nomi di modello, e per un'auto del 2025 la Funky Cat propone ancora "Elettrica 171cv"
senza capacita' della batteria. Sono dati di catalogo da confermare, come per M13-M14 (anche gli anni di inizio di BYD Han
e Tang, 2023, e la batteria da 108,8 kWh della Tang dal 2025 vanno confermati sui dati ufficiali).
Proposta: confermare se chiudere la Funky Cat al 2023 e gli anni delle nuove voci BYD (U21).

### M17 — Catalogo: Citroën ë-C3 presente sia come versione di "C3" sia come modello a se' senza motorizzazioni (invariato)
File: `web/lib/vehicleData.ts:1161-1166` (nel file attuale); modello separato: `web/lib/catalogueSweep.ts:29` ("ë-C3")
In pratica la PR #112 aggiunge "Elettrica ë-C3 113cv" sotto il modello "C3", ma l'elenco modelli Citroën contiene anche "ë-C3"
(dal catalogo esteso, senza motorizzazioni): chi sceglie "ë-C3" trova solo il campo libero, chi sceglie "C3" trova la versione
elettrica, e la stessa auto puo' essere salvata con due nomi. Inoltre le tre motorizzazioni della C3 del 2016 restano con
`yearTo: null` accanto a quella della nuova generazione 2024, come gia' visto in M13. E' una scelta di catalogo (U22).
Proposta: decidere sotto quale nome tenere la ë-C3 e confermare l'anno di fine delle versioni 2016 della C3.

### M18 — Catalogo: le nuove voci di ID.7, ID. Buzz, Smart #1 e #3 si sommano a quelle gia' presenti con nomi diversi (invariato)
File: `web/lib/vehicleData.ts:2505-2514` (Smart #1/#3) e `:2773-2782` (ID. Buzz/ID.7) nel file attuale; voci gia' esistenti:
`web/lib/engineExtensions.ts:146-153` (ID.7, ID. Buzz) e `:811-818` (#1, #3); unione: `web/lib/vehicleData.ts:3181-3196`
In pratica `getEngineVariants` somma `ENGINE_DATA` ed `ENGINE_EXTENSIONS` togliendo solo le etichette identiche, e la PR #113 ha
aggiunto in `ENGINE_DATA` motorizzazioni che esistevano gia' nelle estensioni con un'etichetta diversa. Il menu mostra quindi
doppioni della stessa versione: per la ID.7 "Pro Elettrica 77 kWh 286cv" e "Elettrica 77 kWh 286cv", "Pro S Elettrica 86 kWh 286cv"
e "Elettrica 86 kWh 286cv"; per Smart #1 e #3 "Brabus Elettrica 66 kWh AWD 428cv" e "Brabus 66 kWh 428cv". Per la ID. Buzz
compaiono sia "Elettrica 79 kWh 286cv" (dal 2024) sia "Elettrica 86 kWh 286cv" (dal 2023), con batterie diverse per la stessa
versione; "Elettrica 77 kWh 204cv" ora chiude al 2024 perche' a parita' di etichetta vince la voce di `ENGINE_DATA`. Per la #1
"Elettrica 66 kWh 272cv" parte ora dal 2023 invece che dal 2022 (stesso motivo): chi ha una #1 del 2022 non trova piu' il proprio
anno per quella versione. La e-5008 non ha doppioni (nessuna voce nelle estensioni). Quali etichette e quali anni siano giusti e'
un dato di catalogo da confermare (U23).
Proposta: tenere una sola voce per versione (in `ENGINE_DATA` o nelle estensioni) dopo aver confermato batterie e anni di inizio.

### M19 — Catalogo: le nuove motorizzazioni della Kia Seltos si sommano a quelle gia' presenti nelle estensioni (invariato)
File: `web/lib/vehicleData.ts:1684-1688` (voci aggiunte dalla PR #115); voci gia' esistenti: `web/lib/engineExtensions.ts:731-734`;
unione: `web/lib/vehicleData.ts:3181-3196`
In pratica `getEngineVariants` toglie solo le etichette identiche, quindi per la Seltos il menu mostra cinque versioni:
"1.6 T-GDI 180cv", "1.6 Full Hybrid 154cv" e "1.6 Full Hybrid e-AWD 178cv" dal 2026, piu' "1.6 T-GDI 177cv" e "1.6 CRDi 136cv"
dal 2019 con `yearTo: null`. "1.6 T-GDI 180cv" e "1.6 T-GDI 177cv" sembrano la stessa versione con due potenze diverse, e le voci
della generazione 2019 restano aperte fino a oggi accanto a quelle 2026, come gia' visto in M13 e M18. Quale potenza e quale anno
di fine siano giusti e' un dato di catalogo da confermare (U24).
Proposta: tenere una sola voce per il 1.6 T-GDI e chiudere le versioni 2019 all'anno corretto, dopo averli confermati.

### M20 — Catalogo: le nuove motorizzazioni di ID.5, C40, C10 e T03 si sommano a quelle gia' presenti nelle estensioni (invariato)
File: `web/lib/vehicleData.ts:453-454` (Leapmotor C10/T03), `:2775-2779` (ID.5), `:2850-2857` (C40/EX40), voci aggiunte dalla PR #116;
voci gia' esistenti: `web/lib/engineExtensions.ts:141-145` (ID.5), `:615-618` (C40), `:837-843` (C10, T03); unione: `web/lib/vehicleData.ts:3196-3211`
In pratica `getEngineVariants` toglie solo le etichette identiche, quindi il menu mostra doppioni della stessa versione:
per la T03 "Elettrica 37.3 kWh 95cv" e "Elettrica 95cv"; per la C10 "Elettrica 69.9 kWh 218cv" e "Elettrica RWD 218cv";
per la ID.5 "GTX 4motion 299cv" (2022-2024) e "GTX 77 kWh 299cv" (dal 2021, aperta fino a oggi), accanto alle versioni 174/204cv
delle estensioni e alla "Pro 77 kWh 286cv" nuova; per la C40 "Recharge Single Motor 69 kWh 238cv" e "Recharge Twin 82 kWh AWD 408cv"
chiuse al 2024, accanto a "Elettrica 69 kWh 238cv" e "Elettrica 78 kWh 408cv" delle estensioni aperte fino a oggi (anni di fine e
batteria della Twin, 78 o 82 kWh, in contrasto tra le due fonti). Per la EX40 la versione "Single Motor Extended Range 252cv" e'
indicata con la stessa batteria da 70 kWh della Single Motor: il valore della batteria e' da confermare. Quali etichette, batterie e
anni siano giusti e' un dato di catalogo da confermare (U25), come gia' visto in M18 e M19.
Proposta: tenere una sola voce per versione (in `ENGINE_DATA` o nelle estensioni) dopo aver confermato batterie e anni.

### M21 — Catalogo: nuove motorizzazioni di Audi A5 e BMW X5 accanto a quelle della generazione precedente ancora aperte (invariato)
File: `web/lib/vehicleData.ts:846-851` (A5), `:1096-1101` (X5)
In pratica, come in M13: sotto "A5" le voci 2016 ("2.0 TDI 190cv", "2.0 TFSI 252cv") restano con `yearTo: null` accanto alle
nuove voci 2024 ("2.0 TDI mhev 204cv", "2.0 TFSI 204cv"), quindi per una A5 del 2025 il menu offre insieme motori di due
generazioni diverse; lo stesso succede sotto "X5" per una X5 del 2026 ("30d 3.0 286cv" del 2018 accanto a "40d xDrive 3.0 313cv").
La motorizzazione scelta finisce nel testo della ricerca IA. Le etichette nuove della X5 ("40d xDrive 3.0 313cv",
"40 xDrive 3.0 400cv") hanno anche un formato diverso da quelle gia' presenti ("30d 3.0 286cv"): solo estetico.
Proposta: confermare l'anno di fine delle voci della generazione precedente di A5 e X5 (U26).

### M22 — Catalogo: nuove motorizzazioni della Mini Countryman 2024 accanto a quelle della generazione 2017 ancora aperte (invariato)
File: `web/lib/vehicleData.ts:2006-2015`
In pratica, come in M13 e M21: sotto "Countryman" le voci 2017 ("1.5 Cooper 136cv", "2.0 Cooper S 178cv",
"Cooper SE Plug-in Hybrid 224cv") restano con `yearTo: null` accanto alle cinque nuove voci 2024 ("1.5 C 170cv",
"2.0 S ALL4 218cv", "John Cooper Works ALL4 300cv", le due elettriche), quindi per una Countryman del 2025 il menu offre insieme
motori di due generazioni diverse; la motorizzazione scelta finisce nel testo della ricerca IA.
Proposta: confermare l'anno di fine delle voci 2017 della Countryman (U27).

### M23 — Catalogo: nuove motorizzazioni di BMW Serie 3, Ford Explorer e Stelvio Quadrifoglio accanto a quelle precedenti ancora aperte (invariato)
File: `web/lib/vehicleData.ts:981-990`, `web/lib/vehicleData.ts:725-730`, `web/lib/vehicleData.ts:1489-1494`
In pratica, come in M13, M21 e M22: sotto "Serie 3" le voci 2012/2019 ("318d 2.0 150cv", "320d 2.0 190cv", "330d 3.0 265cv",
"320i 2.0 184cv", "M340i 3.0 374cv") restano con `yearTo: null` accanto alle tre nuove voci 2026 ("318 2.0 Turbo 156cv",
"320 2.0 Turbo 211cv", "M350 xDrive 3.0 443cv"); sotto "Explorer" la "3.0 EcoBoost PHEV 457cv" del 2019 resta aperta accanto alle
tre elettriche 2024; sotto "Stelvio" la "2.9 V6 Bi-Turbo Quadrifoglio 510cv" resta aperta accanto alla "Quadrifoglio Q4 520cv"
del 2026. Per un veicolo del 2026 il menu offre quindi motori di generazioni o aggiornamenti diversi insieme; la motorizzazione
scelta finisce nel testo della ricerca IA.
Proposta: confermare l'anno di fine delle voci precedenti di Serie 3, Explorer e Stelvio Quadrifoglio (U28).

### M24 — Catalogo: Fiat Panda "1.2 8v 69cv GPL" aperta fino all'anno corrente mentre la stessa motorizzazione a benzina finisce nel 2020 (invariato)
File: `web/lib/vehicleData.ts:1316-1321`
In pratica: sotto "Panda" la nuova voce "1.2 8v 69cv GPL" ha `yearFrom: 2012, yearTo: null`, mentre la "1.2 8v 69cv" a benzina,
cioe' lo stesso motore, ha `yearTo: 2020` ed e' stata sostituita dalla "1.0 Hybrid 70cv" del 2020. Per una Panda del 2025 il menu
offre quindi la versione GPL di un motore che il catalogo considera fuori produzione; la motorizzazione scelta finisce nel testo
della ricerca IA.
Proposta: confermare l'anno di fine della Panda 1.2 GPL (U29).

### M25 — Catalogo: nuove motorizzazioni di Citroën C3 Aircross, Suzuki Swift e Hyundai Santa Fe accanto a quelle precedenti ancora aperte (invariato)
File: `web/lib/vehicleData.ts:1193-1199`, `web/lib/vehicleData.ts:2573-2577`, `web/lib/vehicleData.ts:1585-1589`
In pratica, come in M13 e M21-M23: sotto "C3 Aircross" le voci 2017 ("1.2 PureTech 110cv", "1.5 BlueHDi 100cv") restano con
`yearTo: null` accanto alle nuove voci 2024-2025 ("1.2 PureTech 100cv", "1.2 PureTech Hybrid 136cv", l'elettrica 113cv); sotto
"Swift" le voci 2017-2018 ("1.2 Dualjet 90cv", "1.4 Boosterjet Sport 140cv") restano aperte accanto alla "1.2 Dualjet Hybrid 82cv"
del 2024; sotto "Santa Fe" la "2.2 CRDi 200cv" del 2018 resta aperta accanto alla "1.6 T-GDI Hybrid 215cv" del 2024. Per un
veicolo del 2025 il menu offre quindi motori di generazioni diverse insieme; la motorizzazione scelta finisce nel testo della
ricerca IA.
Proposta: confermare l'anno di fine delle motorizzazioni della generazione precedente di C3 Aircross, Swift e Santa Fe (U30).

### M26 — Catalogo: le nuove motorizzazioni di Hyundai i30 N e Dacia Sandero Stepway si sommano a quelle gia' presenti nelle estensioni (invariato)
File: `web/lib/vehicleData.ts:1577-1581` e `web/lib/engineExtensions.ts:760-763` (i30 N); `web/lib/vehicleData.ts:1270-1274` e
`web/lib/engineExtensions.ts:771-776` (Sandero Stepway); unione: `web/lib/vehicleData.ts:3252-3266`
In pratica, come in M18-M20: per "i30 N" il menu mostra sia "2.0 T-GDI Performance 280cv" (2021-2023, nuova) sia
"2.0 T-GDI 280cv" (dal 2017 senza anno di fine, dalle estensioni), cioe' la stessa versione due volte con anni diversi; la
"2.0 T-GDI 250cv" nuova si chiude al 2020 e prevale su quella delle estensioni, mentre la 280cv delle estensioni resta offerta
anche per un'auto del 2025, dopo la fine indicata dalla voce nuova. Per "Sandero Stepway" la "1.0 TCe 90cv" e la
"1.0 TCe ECO-G 100cv" del 2020 restano aperte accanto alle nuove "1.0 TCe 110cv" e "1.2 TCe ECO-G 120cv GPL" del 2025, quindi per un
veicolo del 2025 il menu offre due GPL di generazioni diverse. La motorizzazione scelta finisce nel testo della ricerca IA.
Proposta: tenere una sola voce per ciascuna motorizzazione di i30 N e Sandero Stepway, confermando gli anni di fine (U31).

### M27 — Catalogo: le nuove motorizzazioni della Ford Mustang Mach-E si sommano a quelle gia' presenti nelle estensioni (invariato)
File: `web/lib/vehicleData.ts:1506-1509` e `web/lib/engineExtensions.ts:258-262`; unione in `getEngineVariants` (`web/lib/vehicleData.ts:3268-3282`).
In pratica: `getEngineVariants` toglie solo le etichette identiche, quindi per "Mustang Mach-E" il menu mostra 5 motorizzazioni:
"Standard Range Elettrica 75.7 kWh 269cv" (dal 2021) accanto a "Elettrica 70 kWh 269cv" (dal 2020), e "GT Elettrica 98.8 kWh 487cv"
accanto a "GT 91 kWh 487cv", tutte aperte fino a oggi: la stessa versione compare due volte con capacita' della batteria diverse
(lorda e netta) e anni di inizio diversi. Da confermare anche l'anno di inizio della nuova "SQ7 4.0 TFSI V8 507cv"
(`web/lib/vehicleData.ts:900`, 2024).
Proposta: tenere una sola voce per ciascuna motorizzazione della Mach-E con un unico modo di indicare la batteria, e confermare
l'anno di inizio della SQ7 TFSI (U32).

### M28 — Catalogo: le nuove motorizzazioni della Lancia Delta Integrale si sommano a quelle gia' presenti nelle estensioni (invariato)
File: `web/lib/vehicleData.ts:1809-1814` e `web/lib/engineExtensions.ts:379-383`; unione in `getEngineVariants` (`web/lib/vehicleData.ts:3276-3290`).
In pratica: `getEngineVariants` toglie solo le etichette identiche, quindi per "Delta Integrale" il menu mostra 7 motorizzazioni:
"2.0 Turbo 8v HF Integrale 185cv" (1987-1989) accanto a "2.0 8v Turbo 185cv" (1987-1989), "2.0 Turbo 16v HF Integrale 200cv"
(1989-1991) accanto a "2.0 16v Turbo 200cv" (1989-1994) e "... Evoluzione 210cv" (1991-1992) accanto a "2.0 16v Turbo Evo 210cv"
(1991-1994): la stessa versione compare due volte con anni di fine diversi. Da confermare anche gli anni 2020-2021 delle nuove
Giulia "GTA" e "GTAm" (`web/lib/vehicleData.ts:716-717`).
Proposta: tenere una sola voce per ciascuna motorizzazione della Delta Integrale (togliendo le tre righe delle estensioni o quelle
nuove) con anni confermati, e confermare gli anni di GTA/GTAm (U33).

### M29 — Catalogo: le versioni elettriche della Renault 5 compaiono sia sotto "R5" sia sotto il modello "R5 E-Tech" (invariato)
File: `web/lib/vehicleData.ts:2447-2452` (modello "R5", elenco a `:77`) e `web/lib/vehicleData.ts:2455-2458` (modello "R5 E-Tech",
elenco dei modelli aggiunti a `:202`).
In pratica: la PR #125 aggiunge sotto "R5" le voci "E-Tech Elettrica 40 kWh 95cv/120cv" e "E-Tech Elettrica 52 kWh 150cv", mentre il
modello "R5 E-Tech" offre gia' "Elettrica 40 kWh 120cv" e "Elettrica 52 kWh 150cv" (stessi anni, dal 2024): la stessa auto puo' essere
salvata con due nomi di modello e due etichette diverse, e la versione 95cv esiste solo sotto "R5". Inoltre sotto "R5" restano anche
le versioni storiche (1.4 Turbo 1972-1996), quindi il menu mescola due generazioni distanti cinquant'anni. Stesso schema di M17 e
della copia doppia della Hyundai Inster (PR #98).
Proposta: scegliere un solo modello per la R5 elettrica (spostando la 95cv sotto "R5 E-Tech" e togliendo le tre righe da "R5",
oppure il contrario togliendo "R5 E-Tech") (U34).

### M30 — Catalogo: le motorizzazioni della nuova Nissan Leaf 2026 si sommano a quelle della generazione precedente ancora aperte (invariato)
File: `web/lib/vehicleData.ts:2147-2152`
In pratica: la PR #126 aggiunge "Elettrica 52 kWh 177cv" e "Elettrica 75 kWh 217cv" dal 2026, ma "Elettrica 150cv" (2018) e
"Elettrica e+ 217cv" (2019) restano con `yearTo: null`. Per una Leaf del 2026 il menu offre quattro voci di due generazioni, e due
di queste hanno la stessa potenza (217cv) con nomi diversi: la stessa auto puo' essere salvata con etichette diverse, che finiscono
nel testo della ricerca IA. A differenza della Octavia nella stessa PR, la generazione precedente non e' stata chiusa. Stesso schema
di M13 e M21-M25.
Proposta: confermare l'anno di fine delle due voci 2018/2019 della Leaf (U35).

### M31 — Catalogo: le nuove motorizzazioni del Duster di terza generazione stanno sotto "Duster", mentre "Duster III" resta senza motorizzazioni 
File: `web/lib/vehicleData.ts:1285-1293` (voci "Duster", PR #129); modello separato: `web/lib/vehicleData.ts:152` ("Duster III")
In pratica l'elenco modelli Dacia contiene sia "Duster" sia "Duster III". Le versioni della generazione 2024 ("1.6 Hybrid 140cv",
"1.2 TCe ECO-G 120cv GPL" e ora "1.8 Hybrid 155cv" e "Hybrid-G 150cv 4x4 GPL") stanno sotto "Duster", accanto a quelle della
generazione 2018 ancora aperte ("1.0 TCe 90cv", "1.3 TCe 150cv" con `yearTo: null`); chi sceglie "Duster III" trova solo il campo
libero. La stessa auto puo' quindi essere salvata con due nomi di modello, come gia' visto in M17 e M29. E' una scelta di catalogo (U36).
Proposta: decidere se le versioni 2024 vadano sotto "Duster III" (o togliere "Duster III") e confermare l'anno di fine delle versioni 2018.

### M32 — Catalogo: la Fiat Grande Panda elettrica ha dal 2026 due versioni 113cv con etichette poco distinguibili 
File: `web/lib/vehicleData.ts:1440-1441` (PR #130)
In pratica, per un'auto del 2026 il menu propone sia "Elettrica 113cv" (la versione 2024, senza indicazione della batteria e con
`yearTo: null`) sia "Elettrica 54 kWh 113cv". Chi ha la versione con batteria standard non capisce quale scegliere, e la stessa auto
puo' finire salvata con due etichette diverse. E' una scelta di catalogo (U37).
Proposta: rinominare la prima in "Elettrica 44 kWh 113cv" (o simile) e confermare se resta in vendita dopo il 2026.

### M33 — Catalogo: la marca XPeng compare due volte nel menu, e le nuove motorizzazioni stanno solo sotto la copia nuova 
File: `web/lib/vehicleData.ts:93` ("Xpeng" in `VEHICLE_DATA`) e `:3021` ("Xpeng" in `ENGINE_DATA`), PR #132; marca gia' esistente:
`web/lib/vehicleData.ts:219` (`CATALOGUE_EXTENSIONS`, "XPeng": G6, G9, P7) e `web/lib/catalogueSweep.ts:99` ("XPeng", che contiene
gia' "P7+"); unione delle marche: `getMakes`, `web/lib/vehicleData.ts:285-290`; ricerca motorizzazioni: `getEngineVariants`, `:3327-3341`
In pratica `getMakes` unisce le chiavi con un `Set`, che distingue maiuscole e minuscole: il menu delle marche mostra sia "Xpeng"
(un solo modello, P7+, con le tre motorizzazioni nuove) sia "XPeng" (dieci modelli, P7+ compreso, senza motorizzazioni). Chi sceglie
la marca gia' esistente "XPeng" e poi "P7+" trova solo il campo libero, e la stessa auto puo' finire salvata con due marche diverse.
Proposta: rinominare la chiave "Xpeng" in "XPeng" sia in `VEHICLE_DATA` sia in `ENGINE_DATA`, cosi' le marche si uniscono.
Assegnabile (modifica sotto `web/`, nessuna scelta di prodotto: "XPeng" e' la grafia gia' usata nel repo), rinviato per l'arretrato.
Nota minore: le etichette B03X usano la virgola decimale ("39,8 kWh") mentre B05/B10 accanto usano il punto ("56.2 kWh"): solo estetico.

### M34 — Catalogo: anni di inizio e diciture delle nuove voci della PR #133 da confermare 
File: `web/lib/vehicleData.ts:592-596` (BYD Seal 6, Shark 6), `:2240` (Opel Frontera "1.2 Turbo 100cv"), `:3261` (Flying Flea C6)
In pratica l'elenco degli anni nel modulo del veicolo parte dal `yearFrom` della motorizzazione scelta: Shark 6 e Frontera
"1.2 Turbo 100cv" hanno `yearFrom: 2026`, quindi un veicolo immatricolato nel 2025 (se la commercializzazione europea e' davvero
iniziata nel 2025, come sembra) non puo' essere inserito con l'anno giusto. Dati non verificabili dal codice: da confermare con fonti.
Note estetiche: le etichette Seal 6 mettono l'allestimento dopo l'alimentazione ("DM-i Plug-in Hybrid Boost 183cv") mentre Seal U DM-i
(`:576-577`) lo mette prima ("Comfort DM-i Plug-in Hybrid 218cv"); la nuova voce Frontera senza ibrido e' in fondo all'elenco, lontana
dalla "1.2 Turbo Hybrid 100cv" quasi omonima (`:2235`); l'etichetta Shark 6 ripete "Hybrid" due volte.
Proposta: confermare le date di lancio e, se 2025, portare `yearFrom` a 2025; allineare l'ordine delle parole nelle etichette BYD.
Non assegnato: richiede la conferma di dati esterni (stesso schema di M10-M15).

### M35 — Catalogo: nuove voci della PR #134 (AMG GT, Cayenne elettrica, Jaecoo 9) incomplete o sovrapposte 
File: `web/lib/vehicleData.ts:1999-2004` (AMG GT), `:2394-2395` (Cayenne), `web/lib/catalogueSweep.ts:53` e `web/lib/vehicleData.ts:420-432` (Jaecoo)
In pratica:
- AMG GT: la voce della prima generazione "4.0 V8 Turbo 476cv" (dal 2014) resta aperta fino all'anno corrente (`yearTo: null`)
  accanto alla nuova "GT 55 4MATIC+ 4.0 V8 476cv" (dal 2023): per un'auto del 2024 il menu mostra due motori 4.0 V8 476cv quasi
  identici, e scegliendo il primo si puo' salvare una prima generazione con un anno in cui non era piu' prodotta (stesso schema di M21-M23).
  La "GT 43 ... 422cv" parte dal 2024 sotto "AMG GT", mentre la GT 43 4 porte (dal 2018) e' un modello separato ("AMG GT 4-Door",
  `web/lib/catalogueSweep.ts:70`) senza motorizzazioni: possibile confusione per chi ha la 4 porte. Potenza 422cv da confermare (421 CV?).
- Cayenne: le etichette "Electric 408cv" e "Turbo Electric 857cv" sono in inglese, mentre tutte le altre voci elettriche del catalogo
  (279 in `vehicleData.ts`, 25 in `engineExtensions.ts`, comprese Macan e Taycan accanto) usano "Elettrica": verificato con grep.
- Jaecoo 9: il messaggio della PR parla di motorizzazioni, ma e' stato aggiunto solo il nome del modello a `CATALOGUE_SWEEP`;
  `ENGINE_DATA.auto.Jaecoo` non ha la chiave "Jaecoo 9", quindi scegliendolo compare solo il campo libero del motore e l'elenco
  completo degli anni, a differenza di Jaecoo 5/7/8.
Proposta: chiudere la "4.0 V8 Turbo 476cv" all'ultimo anno della prima generazione (2021?), rinominare le Cayenne in "Elettrica 408cv" /
"Elettrica Turbo 857cv", aggiungere le motorizzazioni della Jaecoo 9.
Non assegnato: l'arretrato blocca i nuovi task; inoltre anno di fine, potenze e motorizzazioni richiedono la conferma di dati esterni
(stesso schema di M10-M15). Solo la rinomina delle etichette Cayenne sarebbe assegnabile senza dati esterni.

### M36 — Catalogo: cinque nuove motorizzazioni della PR #135 iniziano nel 2027, oltre l'anno corrente 
File: `web/lib/vehicleData.ts:3125` (Aprilia RSV4 "Obscure Spe.Ed."), `:3158-3159` (Ducati Panigale V4 "1103cc 218cv" e
"V4 S 1103cc 218cv"), `:3187` (Harley-Davidson "Sprint 440"), `:3246` (Moto Guzzi "The Trip 500"); codice che le usa:
`web/app/(dashboard)/veicoli/nuovo/page.tsx:63-71`.
In pratica: con `yearTo: null` l'ultimo anno e' `CURRENT_YEAR` (2026) e il ciclo va da 2026 a `min(2027, 2026)`, quindi scegliendo una
di queste motorizzazioni il menu degli anni propone solo il 2026, un anno in cui quella versione non esiste ancora (stesso schema di M9).
Per Sprint 440 e The Trip 500 e' l'unica motorizzazione del modello. Le vecchie Panigale V4 sono chiuse al 2026, quindi per il 2027
non c'e' ancora sovrapposizione. Da confermare anche la Hyundai Ioniq 3 (`:1651-1654`): la "Long Range 61 kWh" ha 135cv, meno della
"Standard Range" da 147cv.
Proposta: togliere per ora le voci 2027 (o spostarle a quando l'anno sara' selezionabile) e confermare le potenze della Ioniq 3.
Non assegnato: l'arretrato blocca i nuovi task; inoltre tenere o togliere voci future e' una scelta di catalogo (vedi U8, U17).

### M37 — Catalogo: due nuove motorizzazioni della PR #136 iniziano nel 2027, oltre l'anno corrente 
File: `web/lib/vehicleData.ts:3228` (Kove "450R" "443cc 65cv", unica motorizzazione del modello), `:3318` (Triumph "Tiger 1200"
"1160cc 158cv"); codice che le usa: `web/app/(dashboard)/veicoli/nuovo/page.tsx:63-71`.
In pratica: come in M36, con `yearTo: null` l'ultimo anno e' `CURRENT_YEAR` (2026), quindi scegliendo queste motorizzazioni il menu
degli anni propone solo il 2026, anno in cui non esistono. Per la Tiger 1200 la versione "1160cc 150cv" (2022-2026, prevale su quella
di `web/lib/engineExtensions.ts:922` con la stessa etichetta) resta corretta.
Proposta: togliere per ora le voci 2027 o reinserirle quando il 2027 sara' selezionabile.
Non assegnato: l'arretrato blocca i nuovi task; inoltre e' la stessa scelta di catalogo di U39.

### M38 — Catalogo: Ducati Streetfighter V2 con due motori sovrapposti dopo la PR #137 
File: `web/lib/vehicleData.ts:3178` ("890cc 120cv", dal 2025) e `web/lib/engineExtensions.ts:854` ("955cc 153cv", dal 2022,
`yearTo: null`); codice che li unisce: `web/lib/vehicleData.ts:3370-3384`.
In pratica: le due etichette sono diverse, quindi `getEngineVariants` le tiene entrambe; per una Streetfighter V2 del 2025 o 2026 il
menu propone sia il nuovo 890cc sia il vecchio 955cc, che dal 2025 non e' piu' prodotto, e si puo' salvare una combinazione
motore/anno inesistente (stesso schema di M21-M23). Nella stessa PR, la "Hypermotard 698 Mono" (`web/lib/vehicleData.ts:3180`)
riporta "659cc 110cv": la scheda di serie del monocilindrico e' intorno ai 77-78cv, quindi la potenza va ricontrollata.
Proposta: chiudere la voce "955cc 153cv" in `engineExtensions.ts` con `yearTo: 2024` e correggere la potenza della 698 Mono.
Non assegnato: l'arretrato blocca i nuovi task.

### M39 — Catalogo: Maserati MC20 GT2 Stradale selezionabile in due modi dopo la PR #138 
File: `web/lib/vehicleData.ts:1937` (motorizzazione "GT2 Stradale 3.0 V6 Turbo 640cv" sotto "MC20") e
`web/lib/catalogueSweep.ts:67` (modello a se' "GT2 Stradale" tra le Maserati, senza motorizzazioni).
In pratica: la stessa auto compare sia come modello "GT2 Stradale" (che ricade sul campo motore libero) sia come motorizzazione
della MC20; due utenti con la stessa vettura possono salvarla in modi diversi.
Proposta: togliere "GT2 Stradale" dalla lista Maserati di `catalogueSweep.ts`, lasciando la voce sotto MC20.
Non assegnato: l'arretrato blocca i nuovi task.

### M40 — Catalogo: anni della KTM Duke 890 R da ricontrollare 
File: `web/lib/vehicleData.ts:3243` ("889cc 121cv", `yearFrom: 2023`, `yearTo: null`).
In pratica: la Duke 890 R e' in vendita dal model year 2020 ed e' stata sostituita dalla 990 Duke (gia' a catalogo dal 2024,
riga 3246); con questi anni una 890 R del 2020-2022 non trova la propria motorizzazione e una del 2025 la trova ancora.
Proposta: verificare e portare l'intervallo a `yearFrom: 2020`, `yearTo: 2023`. E' un dato da confermare (come M2).
Non assegnato: l'arretrato blocca i nuovi task.

### M41 — Catalogo: Honda CB1000 Hornet con tre motorizzazioni, una doppia, dopo la PR #139 
File: `web/lib/vehicleData.ts:3214-3217` ("999cc 152cv" e "SP 999cc 157cv") e `web/lib/engineExtensions.ts:871`
("1000cc 157cv", dal 2024).
In pratica: `getEngineVariants` unisce le due liste e scarta solo le etichette identiche, quindi il menu mostra tre voci; "1000cc 157cv"
e "SP 999cc 157cv" sono la stessa versione con etichette diverse, e la SP risulta disponibile dal 2024 invece che dal 2025.
Proposta: togliere la voce "CB1000 Hornet" da `engineExtensions.ts`, lasciando le due di `vehicleData.ts`.
Non assegnato: l'arretrato blocca i nuovi task.

### M42 — Catalogo: Kawasaki H2 "998cc Turbo 209cv" inizia nel 2027, oltre l'anno corrente 
File: `web/lib/vehicleData.ts:3250-3253` ("998cc Turbo 200cv" 2015-2026 e "998cc Turbo 209cv" dal 2027, `yearTo: null`); codice che
le usa: `web/app/(dashboard)/veicoli/nuovo/page.tsx:63-71`.
In pratica: come in M36 e M37, con `yearTo: null` l'ultimo anno e' `CURRENT_YEAR` (2026), quindi scegliendo la 209cv il menu degli anni
propone solo il 2026, anno in cui quella versione non esiste. La 200cv (2015-2026) resta corretta.
Proposta: togliere per ora la voce 2027 o reinserirla quando il 2027 sara' selezionabile.
Non assegnato: l'arretrato blocca i nuovi task; inoltre e' la stessa scelta di catalogo di U39/U40.

### M43 — Catalogo: Lamborghini Urus 650cv e Performante restano aperte accanto alla nuova SE 
File: `web/lib/vehicleData.ts:1828-1832`; codice che le usa: `web/app/(dashboard)/veicoli/nuovo/page.tsx:63-71`.
In pratica: come in M13 e M21-M23, la PR #142 aggiunge la "SE 4.0 V8 Biturbo Plug-in Hybrid 800cv" dal 2024, ma "4.0 V8 Biturbo 650cv"
(dal 2018) e "Performante 4.0 V8 666cv" (dal 2022) restano con `yearTo: null`: per una Urus del 2026 il menu offre anche versioni
che la SE ha sostituito. La motorizzazione scelta finisce nel testo della ricerca IA.
Proposta: confermare l'anno di fine delle versioni 650cv e Performante (U42).
Non assegnato: l'arretrato blocca i nuovi task; e' comunque un dato di catalogo da confermare.

### M44 — Catalogo: quattro nuove motorizzazioni della PR #143 iniziano nel 2027, oltre l'anno corrente 
File: `web/lib/vehicleData.ts:3223,3255-3256,3336` e modelli alle righe 260 e 281 (Honda "Africa Twin" "CRF1150L 1131cc 119cv", Kawasaki "KX327" e "KX327X" "327cc 2T", Suzuki
"GSX-10R" "999cc 152cv", tutte con `yearFrom: 2027` e `yearTo: null`); codice che le usa: `web/app/(dashboard)/veicoli/nuovo/page.tsx:63-71`.
In pratica: come in M36, M37 e M42, l'ultimo anno e' `CURRENT_YEAR` (2026), quindi scegliendo una di queste versioni il menu degli anni
propone solo il 2026, anno in cui non esiste. Per KX327, KX327X e GSX-10R e' l'unica motorizzazione del modello, quindi il modello
compare nel menu ma non si puo' salvare con un anno coerente fino al 2027.
Proposta: stessa decisione di U39 (togliere per ora le voci 2027 o reinserirle quando il 2027 sara' selezionabile).
Non assegnato: l'arretrato blocca i nuovi task; inoltre e' la stessa scelta di catalogo di U39-U41.

### M45 — Catalogo: Yamaha YZF-R9 selezionabile con due nomi di modello dopo la PR #144 (invariato)
File: `web/lib/vehicleData.ts:126` (modello "YZF-R9") e `:3395` (motorizzazione "890cc 119cv" dal 2025); `web/lib/catalogueSweep.ts:277`
(modello "R9" tra le Yamaha, senza motorizzazioni).
In pratica: come in M39, la stessa moto compare nel menu sia come "R9" (che ricade sul campo motore libero) sia come "YZF-R9" (con la
sua motorizzazione); `getModels` scarta solo i nomi identici, quindi restano entrambe e due utenti con la stessa moto possono salvarla in
modi diversi.
Proposta: togliere "R9" dalla lista Yamaha di `catalogueSweep.ts`, lasciando "YZF-R9".
Non assegnato: l'arretrato blocca i nuovi task.

### M46 — Catalogo: Ducati DesertX propone dal 2026 sia la nuova "V2 890cc" sia la "937cc" ancora aperta 
File: `web/lib/vehicleData.ts:3201` ("V2 890cc 110cv" dal 2026, PR #145); `web/lib/engineExtensions.ts:852` ("937cc 110cv" dal 2022,
`yearTo: null`).
In pratica: `getEngineVariants` somma le due liste perche' le etichette sono diverse, quindi il menu della DesertX mostra entrambe le
motorizzazioni e, scegliendo la 937cc, gli anni arrivano fino al 2026 anche se dal 2026 la moto monta il nuovo V2 890cc (stesso schema
di M21-M23).
Proposta: chiudere "937cc 110cv" in `engineExtensions.ts` con `yearTo: 2025`.
Non assegnato: l'arretrato blocca i nuovi task.

### M47 — Catalogo: Ducati DesertX Rally ha solo la versione 2026, gli esemplari 2024-2025 non sono selezionabili 
File: `web/lib/vehicleData.ts:3202` ("890cc 110cv" dal 2026); `web/lib/catalogueSweep.ts:252` (modello "DesertX Rally").
In pratica: prima della PR #145 la DesertX Rally ricadeva sul campo motore libero; ora ha un'unica motorizzazione dal 2026, quindi chi
ha una Rally 2024-2025 (motore 937cc) puo' scegliere solo "890cc" con anni 2026 oppure "Altro". Inoltre l'etichetta "890cc 110cv" non ha
il prefisso "V2" usato per la DesertX alla riga precedente.
Proposta: aggiungere "937cc 110cv" (2024-2025) alla DesertX Rally e uniformare l'etichetta in "V2 890cc 110cv"; anni da confermare (U46).
Non assegnato: l'arretrato blocca i nuovi task.

### M48 — Catalogo: la motorizzazione della "849 Testarossa" (2025) e' sotto il modello "Testarossa" del 1984, non sotto "849 Testarossa" 
File: `web/lib/vehicleData.ts:500-503` (modello "Testarossa" con "849 4.0 V8 Turbo Ibrida 1050cv" dal 2025, PR #146);
`web/lib/catalogueSweep.ts:40` (modello separato "849 Testarossa", senza motorizzazioni).
In pratica: chi sceglie Ferrari "Testarossa" (l'auto 1984-1991) vede anche il V8 ibrido 2025; chi sceglie il modello "849 Testarossa"
non trova nessuna motorizzazione e ricade sul campo libero. La stessa auto e' quindi registrabile sotto due nomi di modello diversi
(stesso schema di M45).
Proposta: spostare "849 4.0 V8 Turbo Ibrida 1050cv" sotto la chiave "849 Testarossa" (eventualmente togliendo il prefisso "849" dall'etichetta).
Non assegnato: l'arretrato blocca i nuovi task.

### M49 — Catalogo: tutte e tre le motorizzazioni della Volkswagen ID. Tiguan (PR #148) iniziano nel 2027, oltre l'anno corrente 
File: `web/lib/vehicleData.ts:2940-2944` ("Elettrica 58 kWh 190cv", "Elettrica 77 kWh 286cv", "4MOTION Elettrica 77 kWh 299cv", tutte
con `yearFrom: 2027` e `yearTo: null`); modello alla riga 90; codice che le usa: `web/app/(dashboard)/veicoli/nuovo/page.tsx:63-71`.
In pratica: come in M36, M37, M42 e M44, l'ultimo anno e' `CURRENT_YEAR` (2026), quindi scegliendo una di queste versioni il menu degli
anni propone solo il 2026, anno in cui non esiste. Sono le uniche motorizzazioni del modello, quindi la ID. Tiguan compare nel menu ma
non si puo' salvare con un anno coerente fino al 2027.
Proposta: stessa decisione di U39 (togliere per ora le voci 2027 o reinserirle quando il 2027 sara' selezionabile).
Non assegnato: l'arretrato blocca i nuovi task; inoltre e' la stessa scelta di catalogo di U39-U41.

### M50 — Catalogo: Kawasaki ZX-6R selezionabile con due nomi di modello e dati diversi dopo la PR #148 
File: `web/lib/vehicleData.ts:111` e `:3289` (modello "Ninja ZX-6R", "636cc 124cv" dal 2026); `web/lib/vehicleData.ts:260` e
`web/lib/engineExtensions.ts:886` (modello "ZX-6R", "636cc 130cv" dal 2013, `yearTo: null`).
In pratica: come in M45, la stessa moto compare nel menu Kawasaki sia come "ZX-6R" sia come "Ninja ZX-6R"; `getModels` scarta solo i
nomi identici, quindi restano entrambe. Le due voci danno potenze diverse per lo stesso 636cc (130cv dal 2013 contro 124cv dal 2026) e,
sotto "Ninja ZX-6R", gli esemplari 2013-2025 non sono selezionabili.
Proposta: tenere un solo nome di modello e riunire le motorizzazioni (130cv 2013-2025, 124cv dal 2026), dopo aver confermato le potenze.
Non assegnato: l'arretrato blocca i nuovi task; potenze e nome da confermare (U49).

### M51 — Catalogo: Honda CBR500R Four, Kawasaki KLE650 e Suzuki SV-7GX (PR #149) hanno solo motorizzazioni dal 2027
File: `web/lib/vehicleData.ts:3255` ("502cc 72cv"), `:3293` ("649cc 70cv") e `:3384` ("645cc 73cv"), tutte con `yearFrom: 2027` e
`yearTo: null`; modelli alle righe 245, 261 e 282; codice che le usa: `web/app/(dashboard)/veicoli/nuovo/page.tsx:63-71`.
In pratica: come in M49, l'ultimo anno proposto e' `CURRENT_YEAR` (2026) e il ciclo parte da `Math.min(from, to)`, quindi scegliendo la
motorizzazione il menu degli anni offre solo il 2026, anno in cui il modello non esiste. Essendo l'unica motorizzazione di ciascun
modello, i tre modelli compaiono nel menu ma non si possono salvare con un anno coerente fino al 2027.
Proposta: stessa decisione di U39/U48 (togliere per ora le voci 2027 o reinserirle quando il 2027 sara' selezionabile).
Non assegnato: l'arretrato blocca i nuovi task; inoltre e' la stessa scelta di catalogo di U39-U41.

### M52 — Catalogo: Kawasaki Z H2 mostra due volte la stessa motorizzazione (PR #155)
File: `web/lib/vehicleData.ts:3349` ("998cc Turbo 200cv", 2020-oggi) e `web/lib/engineExtensions.ts:885` ("998cc 200cv",
2020-oggi); unione in `getEngineVariants` (`web/lib/vehicleData.ts:3510-3523`), che toglie i doppioni solo a parita' di etichetta.
In pratica: per una Z H2 il menu motorizzazioni propone due voci per lo stesso motore con nomi diversi, e veicoli uguali possono
finire salvati con due etichette diverse. Per "R 1300 GS" l'etichetta coincide, quindi a menu compare una sola voce, ma la copia in
`engineExtensions.ts:902` (dal 2023) resta inutile e in contrasto con quella di `ENGINE_DATA` (dal 2024), che e' quella usata.
Proposta: togliere le voci "Z H2" e "R 1300 GS" da `web/lib/engineExtensions.ts`, lasciando quelle di `ENGINE_DATA`.
Non assegnato: l'arretrato blocca i nuovi task; correzione assegnabile appena l'arretrato lo permette.

### M53 — Catalogo: CFMoto 800MT mostra due motorizzazioni diverse per lo stesso motore (PR #156)
File: `web/lib/vehicleData.ts:3171` ("799cc 91cv", dal 2022) e `web/lib/engineExtensions.ts:987` ("799cc 95cv", dal 2021); unione in
`getEngineVariants` (`web/lib/vehicleData.ts:3521-3535`), che toglie i doppioni solo a parita' di etichetta.
In pratica: come in M52, per una 800MT il menu motorizzazioni propone due voci per lo stesso motore con potenze e anni di inizio
diversi, e veicoli uguali possono essere salvati con due etichette diverse.
Proposta: tenere una sola voce (quella di `ENGINE_DATA` oppure quella delle estensioni, uniformando potenza e anno) e togliere l'altra.
Non assegnato: l'arretrato blocca i nuovi task; la scelta del dato corretto (91 o 95 cv, 2021 o 2022) e' di catalogo.

### M54 — Catalogo: la "296 Challenge Stradale" e' una motorizzazione del modello "296 GTB" (PR #160)
File: `web/lib/vehicleData.ts:495-498`
In pratica, come in M48: chi registra una 296 Challenge Stradale deve scegliere il modello "296 GTB" e poi la motorizzazione
"Challenge Stradale 3.0 V6 Turbo 670cv" (non ibrida, accanto alla ibrida 830cv); non esiste un modello a se' nel menu. Se la
versione vada sotto "296 GTB" o sia un modello proprio, e la potenza 670cv, sono dati di catalogo da confermare (U51).
Proposta: confermare i dati; se e' un modello a se', spostare la voce sotto una chiave dedicata aggiunta anche all'elenco Ferrari.

### M55 — Catalogo: quattro motorizzazioni della PR #161 iniziano nel 2027, oltre l'anno corrente
File: `web/lib/vehicleData.ts:3254` (Benelli "Tornado Naked 125", "125cc 15cv"), `:3307` (Ducati "Streetfighter V4", "SP 1103cc 214cv"),
`:3393` (KTM "Duke 790", "799cc 95cv") e `:3444` (Royal Enfield "Himalayan 750", "743cc 55cv"), tutte con `yearFrom: 2027` e
`yearTo: null`; modelli alle righe 224 e 281; codice che le usa: `web/app/(dashboard)/veicoli/nuovo/page.tsx:63-71`.
In pratica: come in M36/M51, l'ultimo anno proposto e' `CURRENT_YEAR` (2026) e il ciclo parte da `Math.min(from, to)`, quindi
scegliendo una di queste motorizzazioni il menu degli anni offre solo il 2026. Per Tornado Naked 125 e Himalayan 750 e' l'unica
motorizzazione del modello, quindi i due modelli si possono salvare solo con un anno in cui non esistevano.
Proposta: stessa decisione di U39/U48 (togliere per ora le voci 2027 o reinserirle quando il 2027 sara' selezionabile).
Non assegnato: l'arretrato blocca i nuovi task; inoltre e' la stessa scelta di catalogo di U39-U41.

### M56 — Catalogo: la motorizzazione Ducati "Desmo450 SM" della PR #162 inizia nel 2027, oltre l'anno corrente
File: `web/lib/vehicleData.ts:3306` (`"Desmo450 SM": [{ label: "450cc 63,5cv", yearFrom: 2027, yearTo: null }]`); modello aggiunto
alla riga 227; codice che la usa: `web/app/(dashboard)/veicoli/nuovo/page.tsx:63-71`.
In pratica: come in M55, l'ultimo anno proposto e' `CURRENT_YEAR` (2026) e il ciclo parte da `Math.min(from, to)`, quindi il menu
degli anni offre solo il 2026. E' l'unica motorizzazione del modello, quindi la moto si puo' salvare solo con un anno in cui non
esisteva. Si risolve da solo dal 1 gennaio 2027 (`CURRENT_YEAR` e' calcolato a runtime).
Proposta: stessa decisione di U39/U48/M55 (togliere per ora la voce 2027 o lasciarla, visto che il 2027 e' a pochi giorni).
Non assegnato: l'arretrato blocca i nuovi task; inoltre e' la stessa scelta di catalogo di U39-U41.

### M57 — Catalogo: le cinque motorizzazioni nuove della PR #168 iniziano nel 2027, oltre l'anno corrente
File: `web/lib/vehicleData.ts:874-875` (Audi A2 "e-tron 52 kWh 170cv" e "e-tron 84 kWh 326cv"), `:2985` (VW T-Roc
"R 2.0 TSI Mild Hybrid 333cv") e `:3585-3586` (Yamaha "RW700" e "RW700 Explore", "689cc 69cv"), tutte con `yearFrom: 2027` e
`yearTo: null`; codice che le usa: `web/app/(dashboard)/veicoli/nuovo/page.tsx:63-71`.
In pratica: come in M55/M56, l'ultimo anno proposto e' `CURRENT_YEAR` (2026) e il ciclo parte da `Math.min(from, to)`, quindi
scegliendo una di queste motorizzazioni il menu degli anni offre solo il 2026. Per RW700 e RW700 Explore e' l'unica motorizzazione
del modello. Si risolve da solo dal 1 gennaio 2027 (`CURRENT_YEAR` e' calcolato a runtime), cioe' fra tre giorni.
Proposta: stessa decisione di U39/U48/M55/M56; dato che il 2027 e' a pochi giorni, lasciare le voci e' ragionevole.
Non assegnato: l'arretrato blocca i nuovi task; inoltre e' la stessa scelta di catalogo di U39-U41.

### M58 — Catalogo: la motorizzazione Triumph Street Triple RS "798cc 135cv" della PR #169 inizia nel 2027
File: `web/lib/vehicleData.ts:3530` (`yearFrom: 2027`, `yearTo: null`); codice che la usa: `web/app/(dashboard)/veicoli/nuovo/page.tsx:63-71`.
In pratica: come in M57, scegliendo questa motorizzazione il menu degli anni offre solo il 2026, anno in cui la moto montava il 765cc
(che resta selezionabile per il 2023-2026). Si risolve da solo dal 1 gennaio 2027 (`CURRENT_YEAR` e' calcolato a runtime).
Proposta: stessa decisione di M55-M57; lasciare la voce e' ragionevole.
Non assegnato: l'arretrato blocca i nuovi task; inoltre e' la stessa scelta di catalogo di U39-U41.

### M59 — Catalogo: due motorizzazioni nuove della PR #170 iniziano nel 2027, oltre l'anno corrente
File: `web/lib/vehicleData.ts:631` (Chevrolet Corvette "Grand Sport 6.7 V8 535cv") e `:3493` (Royal Enfield "Continental GT 750"
"743cc 55cv"), entrambe con `yearFrom: 2027` e `yearTo: null`; codice che le usa: `web/app/(dashboard)/veicoli/nuovo/page.tsx:63-71`.
In pratica: come in M57/M58, scegliendo una di queste motorizzazioni il menu degli anni offre solo il 2026. Per la Continental GT 750 e'
l'unica motorizzazione del modello. Si risolve da solo dal 1 gennaio 2027 (`CURRENT_YEAR` e' calcolato a runtime), cioe' fra due giorni.
Proposta: stessa decisione di M55-M58; lasciare le voci e' ragionevole.
Non assegnato: l'arretrato blocca i nuovi task; inoltre e' la stessa scelta di catalogo di U39-U41.

### M60 — Catalogo: la motorizzazione Triumph "Bonneville T40" della PR #171 inizia nel 2027, oltre l'anno corrente
File: `web/lib/vehicleData.ts:3548` ("398cc 32cv", `yearFrom: 2027`, `yearTo: null`); codice che la usa: `web/app/(dashboard)/veicoli/nuovo/page.tsx:63-71`.
In pratica: e' l'unica motorizzazione del modello, quindi scegliendo "Bonneville T40" il menu degli anni offre solo il 2026, anno precedente
all'inizio della motorizzazione. Si risolve da solo dal 1 gennaio 2027 (`CURRENT_YEAR` e' calcolato a runtime), cioe' da domani.
Proposta: stessa decisione di M55-M59; lasciare la voce e' ragionevole.
Non assegnato: l'arretrato blocca i nuovi task; inoltre e' la stessa scelta di catalogo di U39-U41.

## Rilievi esaminati e non trasformati in task
- `web/lib/engineExtensions.ts:3-6` dice di aggiungere le nuove motorizzazioni li' "invece di gonfiare ENGINE_DATA", ma le PR di
  catalogo recenti (#99-#104) modificano direttamente `ENGINE_DATA`. Nessun effetto per l'utente; spostare i dati sarebbe
  riordino, non correzione di un difetto.
- Etichetta "AMG GLC63 S E Performance 2.0 Turbo Hybrid 680cv" (`web/lib/vehicleData.ts:1897`) con formato diverso da
  "C63 AMG ..." (`:1866`): solo estetico.
- `web/lib/chatHistory.ts:1-3`: importa i tre file di traduzione completi per leggere tre stringhe. E' usato solo lato server
  (route della chat e pagina documenti), quindi non pesa sul bundle del browser; il file e' comunque spostato dalla PR #91.
- `web/lib/validation.ts:50`: `collapseWhitespace` ha lo stesso nome di un helper di `web/lib/extractedText.ts:46` con
  comportamento diverso. E' un rischio di confusione futura, non un difetto osservato: niente refactoring.
- `maxLength={80}` ripetuto in `web/app/(dashboard)/veicoli/nuovo/page.tsx` e limite privato nella route di ricerca: riordino, non un difetto.
- `web/app/(dashboard)/veicoli/[id]/page.tsx:77-84`: il testo di ricerca predefinito non uniforma gli spazi; l'effetto si
  risolve lato server con la PR #96.
- `GlobalSearch.tsx:44-46` e `:31`: invariati rispetto allo scan del 10/10 (vedi U16).

- PR #158: Honda "Transalp" (`web/lib/vehicleData.ts:3321`), KTM "890 Adventure" (`:3385`), Suzuki "V-Strom 800DE" (`:3455`) e
  Triumph "Scrambler 1200" (`:3488`) hanno ora la stessa etichetta sia in `ENGINE_DATA` sia in `web/lib/engineExtensions.ts`
  (`:878`, `:910`, `:891`, `:925`). Le etichette coincidono e `getEngineVariants` scarta i doppioni, quindi il menu mostra una
  sola voce: ridondanza innocua, toglierla sarebbe riordino.

- PR #114: le versioni della S3 compaiono ora sia sotto il modello "S3" sia sotto "A3" ("2.0 TFSI S3 ...", gia' presenti), e lo
  stesso vale per "SQ5"/"Q5" e "SQ8"/"Q8": la stessa auto puo' essere salvata con due nomi di modello, come gia' accadeva per
  altre coppie (M14, M17). Gli anni coincidono con quelli delle voci gia' esistenti; l'anno di inizio 2016 della SQ5 3.0 TDI e'
  ripreso dalla voce gia' presente sotto Q5. Scelta di catalogo, non un difetto del codice.

- PR #120: "GR Yaris" ha ora le stesse due etichette sia in `ENGINE_DATA` (`web/lib/vehicleData.ts:2639-2642`) sia in
  `web/lib/engineExtensions.ts:522-525`; prevale la voce di `ENGINE_DATA`, che chiude la 261cv al 2023 (prima era aperta).
  Le righe nelle estensioni sono ormai inutilizzate ma innocue: toglierle sarebbe riordino, non correzione di un difetto.

- PR #131: KTM "1390 Super Duke R" ha ora la stessa etichetta "1350cc 190cv" sia in `ENGINE_DATA` (`web/lib/vehicleData.ts:3190`)
  sia in `web/lib/engineExtensions.ts:912`, e il modello compare sia in `CATALOGUE_EXTENSIONS` (`:269`) sia in
  `web/lib/catalogueSweep.ts:262`. Le funzioni di unione scartano i doppioni, quindi il menu mostra una sola voce: ridondanza
  innocua, toglierla sarebbe riordino.

- PR #144: BMW "M 1000 RR" ha ora le motorizzazioni sia in `ENGINE_DATA` (`web/lib/vehicleData.ts:3170-3173`) sia in
  `web/lib/engineExtensions.ts:905` con la stessa etichetta "999cc 212cv"; prevale la voce di `ENGINE_DATA`, che chiude la 212cv al
  2024, quindi il menu mostra due voci coerenti. Anche "#5" (Smart) e "M 1000 RR" nelle liste dei modelli erano gia' in
  `web/lib/catalogueSweep.ts` e vengono scartati come doppioni. Ridondanza innocua, toglierla sarebbe riordino.

- PR #150: Suzuki "GSX-8S" ha la stessa etichetta "776cc 83cv" sia in `ENGINE_DATA` (`web/lib/vehicleData.ts:3384`) sia in
  `web/lib/engineExtensions.ts:890`, e Royal Enfield "Bear 650" compare sia in `CATALOGUE_EXTENSIONS` (`:281`) sia in
  `web/lib/catalogueSweep.ts:271`. Le funzioni di unione scartano i doppioni: ridondanza innocua, toglierla sarebbe riordino.

## Richiede intervento umano
- U1 — Il limite d'uso condiviso si appoggia a righe che l'account puo' rimuovere: serve una struttura dedicata in `supabase/`.
- U2 — La pausa del riquadro motorsport vive nella memoria di istanza e ha una durata fissa (`web/lib/motorsport.ts`).
- U3 — Risposta del middleware per le API senza sessione: serve il via libera del proprietario.
- U4 — Rendere idempotente l'invio della chat: serve una migrazione.
- U5 — Decidere se una risposta vuota del modello principale debba tentare il modello di riserva: e' una scelta di costo.
- U6 — Decidere come mostrare il testo di riserva nel client (bolla o messaggio d'errore).
- U7 — Decidere se, scelto "Altro", il motore scritto a mano debba essere obbligatorio.
- U8 — Decidere se gli anni vadano limitati al periodo della motorizzazione o offerti sempre per intero.
- U11 — Portare a livello di database i limiti di lunghezza e il controllo di marca/modello non vuoti di `vehicles` (migrazione).
- U12 — Civic Type R (`web/lib/vehicleData.ts:1448-1449`): confermare anno 2022 e fine `null` invece di 2026.
- U13 — Valutare una pulizia una tantum delle righe di riserva gia' salvate in `chat_messages` (toglierebbe anche il confronto testuale in `web/lib/chatHistory.ts`).
- U14 — Confermare le potenze di Audi Q6 e-tron, A6 e-tron e Peugeot E-208 GTi.
- U15 — Confermare l'anno di inizio di Jeep Avenger 4xe e il formato delle etichette Polestar 3/4.
- U16 — Decidere se, quando una ricerca fallisce, i risultati precedenti vadano nascosti.
- U17 — Renault 5 Turbo 3E (`web/lib/vehicleData.ts:2301`): confermare l'anno di inizio (oggi 2027, oltre l'anno corrente).
- U18 — Confermare anni di inizio di Jeep Wagoneer S e AMG GLC63 S E Performance, potenze di Seal U DM-i AWD, Wagoneer S, Jeep Recon e Lancia Gamma 2026, e se la DM-i debba stare sotto "Seal U" (M10, M11, M12).
- U19 — Confermare gli anni di fine delle generazioni precedenti di iX3, Macan e Twingo, l'anno di inizio della AMG GLE63 S, le versioni della ID. Cross e decidere se tenere "ID.2all" accanto a "ID. Polo" (M13, M14).
- U20 — Confermare l'anno di inizio della Toyota Yaris Cross 1.5 Hybrid 130cv (M15).
- U21 — Decidere se chiudere "Ora Funky Cat" all'arrivo di "Ora 03" e confermare gli anni di BYD Han e Tang (M16).
- U22 — Decidere se la Citroën ë-C3 vada sotto "C3" o sotto il modello "ë-C3" e confermare la fine delle versioni 2016 della C3 (M17).
- U23 — Scegliere un'unica voce per ciascuna motorizzazione di ID.7, ID. Buzz, Smart #1 e #3, confermando batterie (ID. Buzz 79 o 86 kWh) e anni di inizio (Smart #1 2022 o 2023) (M18).
- U24 — Kia Seltos: confermare la potenza del 1.6 T-GDI (177 o 180cv) e l'anno di fine delle versioni 2019, tenendo una sola voce per versione (M19).
- U25 — ID.5, C40, Leapmotor C10 e T03: scegliere un'unica voce per ciascuna motorizzazione, confermando batteria della C40 Twin (78 o 82 kWh), anno di fine della C40 e batteria della EX40 Extended Range (M20).
- U26 — Audi A5 e BMW X5: confermare l'anno di fine delle motorizzazioni della generazione precedente, oggi aperte fino all'anno corrente (M21).
- U27 — Mini Countryman: confermare l'anno di fine delle motorizzazioni della generazione 2017, oggi aperte accanto a quelle 2024 (M22).
- U28 — BMW Serie 3, Ford Explorer e Alfa Romeo Stelvio: confermare l'anno di fine delle motorizzazioni precedenti, oggi aperte accanto a quelle nuove (M23).
- U29 — Fiat Panda: confermare l'anno di fine della "1.2 8v 69cv GPL", oggi aperta mentre la stessa motorizzazione a benzina finisce nel 2020 (M24).
- U30 — Citroën C3 Aircross, Suzuki Swift e Hyundai Santa Fe: confermare l'anno di fine delle motorizzazioni della generazione precedente, oggi aperte accanto a quelle nuove (M25).
- U31 — Hyundai i30 N e Dacia Sandero Stepway: scegliere un'unica voce per ciascuna motorizzazione tra `ENGINE_DATA` e le estensioni, confermando l'anno di fine della i30 N 280cv e delle Sandero Stepway 2020 (M26).
- U32 — Ford Mustang Mach-E e Audi SQ7: scegliere un'unica voce per ciascuna motorizzazione della Mach-E tra `ENGINE_DATA` e le estensioni (capacita' lorda o netta della batteria, anno di inizio 2020 o 2021) e confermare l'anno di inizio della SQ7 4.0 TFSI 507cv (M27).
- U33 — Lancia Delta Integrale e Alfa Romeo Giulia GTA/GTAm: scegliere un'unica voce per ciascuna motorizzazione della Delta Integrale tra `ENGINE_DATA` e le estensioni (anni di fine 1991/1992 o 1994) e confermare gli anni 2020-2021 di GTA e GTAm (M28).
- U34 — Renault R5 elettrica: decidere se le versioni E-Tech vadano sotto "R5" o sotto il modello "R5 E-Tech", tenendone una sola copia e includendo la versione 40 kWh 95cv (M29).
- U35 — Nissan Leaf: confermare l'anno di fine delle motorizzazioni 2018/2019 (150cv, e+ 217cv), oggi aperte accanto a quelle 2026 (M30).
- U36 — Dacia Duster: decidere se le motorizzazioni della generazione 2024 vadano sotto "Duster" o sotto il modello "Duster III" e confermare l'anno di fine delle versioni 2018 (M31).
- U37 — Fiat Grande Panda: distinguere nelle etichette le due versioni elettriche 113cv (batteria) e confermare l'anno di fine di quella 2024 (M32).
- U38 — Mercedes-AMG GT, Porsche Cayenne e Jaecoo 9: confermare l'anno di fine della prima generazione AMG GT, la potenza della GT 43 e le motorizzazioni della Jaecoo 9 (M35).
- U39 — Aprilia RSV4 Obscure, Ducati Panigale V4 2027, Harley-Davidson Sprint 440, Moto Guzzi The Trip 500: decidere se tenere in catalogo versioni con inizio 2027; confermare le potenze della Hyundai Ioniq 3 (M36).
- U40 — Kove 450R e Triumph Tiger 1200 158cv: stessa decisione di U39 sulle versioni con inizio 2027 (M37).
- U41 — Kawasaki H2 209cv: stessa decisione di U39 sulle versioni con inizio 2027 (M42).
- U42 — Lamborghini Urus: confermare l'anno di fine delle versioni 650cv e Performante, oggi aperte accanto alla SE del 2024 (M43).
- U43 — Honda Africa Twin CRF1150L, Kawasaki KX327/KX327X, Suzuki GSX-10R: stessa decisione di U39 sulle versioni con inizio 2027 (M44).
- U44 — Yamaha YZF-R9: confermare che "R9" in `web/lib/catalogueSweep.ts` vada tolto a favore di "YZF-R9" (M45); assegnabile quando l'arretrato lo permette.
- U45 — Ducati DesertX: confermare la chiusura al 2025 della "937cc 110cv" ora che c'e' la V2 890cc del 2026 (M46); assegnabile quando l'arretrato lo permette.
- U46 — Ducati DesertX Rally: confermare gli anni della versione 937cc (2024-2025) da aggiungere accanto alla 890cc del 2026 (M47).
- U47 — Ferrari Testarossa: confermare che la motorizzazione 2025 vada spostata sotto il modello "849 Testarossa" (M48); assegnabile quando l'arretrato lo permette.
- U48 — Volkswagen ID. Tiguan: tutte le versioni partono dal 2027 (M49); stessa scelta di U39.
- U49 — Kawasaki ZX-6R: scegliere un solo nome di modello e confermare le potenze 2013-2025 e dal 2026 (M50).
- U50 — Honda CBR500R Four, Kawasaki KLE650, Suzuki SV-7GX: decidere se tenere ora le voci con anno di inizio 2027 (M51).
- U51 — Ferrari 296 Challenge Stradale: confermare se e' un modello a se' o una versione della "296 GTB" e la potenza 670cv (M54).

## Gia' in PR
- #98: copia doppia di Hyundai Inster.
- #96: uniformare gli spazi nel testo della ricerca IA (copre anche il testo predefinito della pagina veicolo).
- #91: testi di riserva in un modulo dedicato e `check:cache`; stesso file di M4.
- #68: migrazione di rafforzamento della RLS (solo `supabase/`).
