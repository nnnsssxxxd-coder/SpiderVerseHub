# SpiderVerseHub

Laboratorio web didattico, mobile-first, per esplorare elementi chimici e modelli teorici di materiali ispirati alla seta di ragno.

## Pubblicazione
Il sito è una web app statica HTML/CSS/JavaScript, pronta per GitHub Pages. I dati dei progetti e della cronologia sono salvati localmente nel browser tramite `localStorage`.

## Stima automatica delle combinazioni
Quando vengono selezionati due o più elementi, il laboratorio aggiorna automaticamente quattro indicatori comparativi: resistenza strutturale relativa, adesività potenziale, elasticità potenziale e stabilità termica relativa. Il calcolo usa un modello euristico trasparente basato sulla presenza relativa di famiglie elementari; mostra intervalli ampi (±20 punti) per rendere visibile l'incertezza.

Questi punteggi non sono MPa, Newton, kg, temperature operative o percentuali di una sostanza. Non predicono una reazione, una formula stechiometrica, una fase o una microstruttura: la sola lista di elementi non contiene informazioni sufficienti. Per una previsione fisica attendibile servirebbero almeno composizione quantitativa, struttura, processo di fabbricazione e dati sperimentali di riferimento. Le stime sono quindi confronti didattici preliminari, non risultati sperimentali.

## Limiti scientifici e sicurezza
- L'inventario degli elementi non equivale a una formula molecolare o a una reazione validata.
- Gli indici non rappresentano proprietà misurate e non vanno convertiti in carichi sostenibili o prestazioni reali.
- Non sono fornite istruzioni di sintesi, dosaggi o procedure sperimentali.
- Non inserire dati personali o credenziali: il sito statico non implementa account né sincronizzazione cloud.

## Dati
I simboli, i nomi, i numeri atomici e le masse atomiche standard indicative sono una tavola periodica di riferimento; per uso professionale verificare i valori aggiornati nelle fonti IUPAC/NIST.
