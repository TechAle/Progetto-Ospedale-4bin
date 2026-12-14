---
name: Ospedale di Novara
tagline: Un gestionale ospedaliero, in WPF e nel browser
description: Progetto scolastico in gruppo con due implementazioni dello stesso dominio, un'app WPF in C# con LINQ e Task in parallelo e una versione web in JavaScript che legge i CSV nel browser. Sono stato capo gruppo e ho sviluppato entrambe le versioni.
highlight: C# e WPF · 2 versioni · parallelismo
stack:
  linguaggi: [C#, JavaScript]
  desktop: [WPF]
  backend: [.NET]
types: [fullstack, concorrenza]
priority: 4
status: finished
start_date: 2020-04
end_date: 2020-06
---

Lo stesso gestionale ospedaliero costruito due volte, in WPF e nel browser, per capire come cambia il progetto quando cambiano i vincoli.

## Contesto

Progetto assegnato alla classe 4BIN dell'ITIS Fauser di Novara, anno scolastico 2019-2020, con l'ospedale maggiore di Novara come dominio. Il lavoro era diviso per gruppi e toccava più materie: Informatica, Sistemi e Reti, Tecnologia e Progettazione, Matematica, ognuna con la sua documentazione.

Io ero il capo gruppo, in una squadra di tre persone. Il requisito era leggere i dati dell'ospedale da file CSV, ricostruire l'organizzazione in padiglioni e reparti e rispondere a due domande: chi è il primario di un reparto e quanti contagi da coronavirus ci sono.

## Il mio ruolo

Capo gruppo: coordinamento del lavoro tra le materie e sviluppo del progetto. Ho lavorato sia alla versione desktop sia a quella web, e alla parte di analisi che legava i due.

## Screenshot

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/TechAle/Progetto-Ospedale-4bin/master/docs/screenshots/selezione.jpg" alt="Elenco dei reparti divisi per padiglione" width="430"></td>
    <td><img src="https://raw.githubusercontent.com/TechAle/Progetto-Ospedale-4bin/master/docs/screenshots/web.jpg" alt="Reparto selezionato con l'elenco dei medici e il primario" width="430"></td>
  </tr>
</table>

## Cosa fa

- **Carica i dati**: legge i CSV di medici e pazienti, con i controlli sul nome del file e sui dati mancanti.
- **Ricostruisce l'ospedale**: 27 padiglioni, ognuno con i suoi reparti, e per ogni reparto il primario.
- **Risponde alle domande**: dato un reparto, restituisce il primario; per i contagi conta i pazienti positivi dividendo il lavoro su due task in parallelo.
- **Aggiorna il dataset**: permette di ricaricare i file senza riavviare il programma.
- **Versione web**: la stessa logica nel browser, con il CSV letto dal client e i dati tenuti in `localStorage`, così la pagina ricorda l'ultimo caricamento.

## Perché è interessante

Lo stesso problema ha due vincoli diversi. Sul desktop contano il modello a oggetti e il parallelismo, con classi per persona, medico, paziente e reparto e un conteggio diviso su due task. Nel browser conta il parsing del file e la persistenza senza server, quindi tutto vive in JavaScript e in `localStorage`.

Risolverlo due volte è il modo in cui ho capito che il dominio è lo stesso ma le costrizioni no, e che la scelta di dove mettere la logica cambia il progetto più del linguaggio.

## Architettura

La versione desktop è un'applicazione WPF in C#: un modello a oggetti con persona, medico, paziente, reparto, padiglione e ospedale, e una finestra che coordina caricamento, avvio e aggiornamento. L'analisi usa LINQ per estrarre i reparti e `Task` per dividere il conteggio dei contagi su due metà dell'ospedale.

La versione web è HTML, CSS e JavaScript senza framework: legge il file caricato, lo divide in righe e colonne, costruisce le tendine dei padiglioni e dei reparti e salva il risultato in `localStorage`.

## Scelte tecniche

- **Lo stesso dominio implementato due volte**: non è un doppione, è un esercizio diverso. Sul desktop il problema è il modello a oggetti e il parallelismo; nel browser è il parsing e la persistenza senza server.
- **CSV come formato unico**: sia l'app sia il sito leggono gli stessi file, quindi i due progetti si possono confrontare sugli stessi dati.
- **Conteggio diviso su due task**: il conteggio dei contagi era l'occasione per usare il parallelismo in modo misurato, con due metà dell'ospedale e un'attesa finale.
- **Persistenza nel browser con `localStorage`**: senza backend, l'unico modo per non ricaricare il file a ogni visita.

## Stato e limiti

Progetto scolastico, concluso e valutato: funzionano caricamento, ricerca del primario, conteggio dei contagi e versione web.

I limiti sono quelli di un lavoro scolastico del 2020: la logica sta nel code-behind della finestra invece che in un livello separato; i file CSV hanno un formato rigido; non ci sono test automatici; e nel repository sono rimasti anche i file di build (`.exe`, `obj/`, `bin/`), che oggi toglierei.
