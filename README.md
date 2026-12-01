# SpiderVerseHub

Laboratorio web didattico, mobile-first, per esplorare i 118 elementi e calcolare la composizione di formule chimiche.

## Funzioni
- Tavola ricercabile con tutti i 118 elementi, numero atomico, nome e massa atomica indicativa.
- Parser di formule chimiche con indici, parentesi tonde/quadre e idrati (separatore ·).
- Calcolo della massa molare, numero totale di atomi, formula empirica e percentuali in massa per elemento.
- Catalogo didattico di composti comuni per riconoscere alcune formule note.
- Progetti e cronologia salvati localmente nel browser; esportazione JSON.

## Precisione e limiti scientifici
Il calcolo stechiometrico usa le masse atomiche riportate nel dataset. I valori sono valori standard/abridged di riferimento, non masse isotopiche esatte per ogni campione. Per gli elementi senza nuclidi stabili si usa il numero di massa dell'isotopo più longevo riportato dalla fonte; per gli elementi con intervalli naturali si usa un valore convenzionale, quindi la massa effettiva può variare. Per risultati di riferimento usare le tabelle CIAAW/IUPAC aggiornate.

Il parser verifica la sintassi e la composizione atomica della formula. **Non dimostra** che una formula arbitraria corrisponda a un composto stabile, isolabile o documentato: per questo serve una fonte chimica affidabile. Il catalogo interno è limitato ai composti elencati nel codice.

La sola selezione di elementi non definisce rapporti stechiometrici né una reazione. Le proprietà meccaniche (resistenza, adesività, elasticità), termiche e di infiammabilità non si possono dedurre dalla formula molecolare: dipendono da struttura, fase, microstruttura, processo, condizioni e misure sperimentali. Gli slider sono parametri illustrativi manuali, non previsioni scientifiche. Non vengono convertiti in kg, MPa o Newton.

## Fonti per i dati atomici
- IUPAC, Periodic Table of Elements (rilascio 2022 basato sui dati CIAAW 2021): https://iupac.org/what-we-do/periodic-table/
- CIAAW / IUPAC, Atomic Weights: https://ciaaw.org/atomic-weights.htm
- Tabella web dei pesi atomici IUPAC/CIAAW 2023, con aggiornamenti 2024 per Zr, Gd e Lu: https://iupac.qmul.ac.uk/AtWt/

## Pubblicazione
Il sito è una web app statica HTML/CSS/JavaScript pronta per GitHub Pages. In **Settings → Pages**, imposta **Build and deployment → Source: GitHub Actions**. Il workflow non tenta di abilitare Pages da solo perché la creazione del sito richiede permessi amministrativi che il token standard di Actions non possiede.

## Privacy e sicurezza
Progetti e cronologia restano nel browser tramite localStorage; non sono sincronizzati tra dispositivi. Non inserire dati personali o credenziali. Il laboratorio non fornisce istruzioni di sintesi, dosaggi o procedure sperimentali.