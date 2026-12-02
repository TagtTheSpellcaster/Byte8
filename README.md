# BYTE-8

![Version](https://img.shields.io/badge/version-1.2.0-informational)
[![Licenza codice: GPL v3](https://img.shields.io/badge/licenza%20codice-GPL%20v3-blue)](https://www.gnu.org/licenses/gpl-3.0.html)
[![Licenza contenuti: CC BY-SA 4.0](https://img.shields.io/badge/licenza%20contenuti-CC%20BY--SA%204.0-lightgrey)](https://creativecommons.org/licenses/by-sa/4.0/deed.it)
[![HTML5](https://img.shields.io/badge/HTML5-single--file-orange)](https://developer.mozilla.org/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-yellow)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)](#requisiti)

**BYTE-8** è un simulatore didattico di un computer immaginario a 8 bit, ispirato ai microcomputer della metà degli anni Settanta. Riproduce una CPU semplice, una memoria RAM da 256 byte, un assemblatore, un pannello frontale con interruttori e lampadine e un percorso didattico interattivo.

L'applicazione è realizzata in un unico file HTML autonomo. Non richiede installazione, server, compilazione, librerie esterne o connessione a Internet.

[Puoi usarla qui](https://tagtthespellcaster.github.io/Byte8/)

## Indice

- [Obiettivi e impostazione](#obiettivi-e-impostazione)
- [Evoluzione del progetto](#evoluzione-del-progetto)
- [Caratteristiche principali](#caratteristiche-principali)
- [Architettura della macchina](#architettura-della-macchina)
- [Set di istruzioni](#set-di-istruzioni)
- [Assembler](#assembler)
- [Pannello frontale](#pannello-frontale)
- [Interfaccia](#interfaccia)
- [Percorso didattico](#percorso-didattico)
- [Esempi inclusi](#esempi-inclusi)
- [Avvio](#avvio)
- [Limiti del modello](#limiti-del-modello)
- [Tecnologie](#tecnologie)
- [Licenza](#licenza)

## Obiettivi e impostazione

BYTE-8 nasce per rendere osservabile il funzionamento elementare di un computer, non soltanto per calcolare risultati.

L'utente può seguire il percorso di un'istruzione dalla memoria alla CPU, osservare i valori binari nei registri, vedere come l'ALU modifica i dati e controllare il Program Counter durante l'esecuzione. Il pannello frontale permette inoltre di inserire direttamente i byte in RAM, senza passare dall'assembler.

La macchina è volutamente semplice e coerente: dispone di un set di istruzioni ridotto, registri a 8 bit e memoria limitata. Le semplificazioni servono a rendere leggibili i meccanismi di base senza introdurre la complessità di un'architettura commerciale reale.

## Evoluzione del progetto

Il lavoro è partito da un prototipo didattico essenziale: una CPU virtuale a 8 bit, alcuni registri rappresentati da otto LED, una RAM di 256 byte e un piccolo linguaggio assembly. Il primo obiettivo era mostrare come una sequenza di bit potesse diventare un'istruzione e come un'operazione aritmetica modificasse i registri.

La prima estensione ha introdotto un tutorial integrato, con spiegazioni ed esercizi progressivi. La versione 1.2 sviluppa quell'impostazione in una macchina didattica più completa.

Rispetto al prototipo iniziale, la versione 1.2 introduce o consolida:

- un set di istruzioni più ampio, con accesso alla RAM, operazioni logiche, incrementi, decrementi e salti condizionati;
- un assembler con etichette, direttive per i dati e risoluzione degli indirizzi;
- la distinzione visiva tra istruzioni e dati nella memoria condivisa;
- un pannello frontale ispirato ai computer da laboratorio degli anni Settanta;
- l'inserimento e l'esecuzione di programmi direttamente in codice macchina;
- l'esecuzione continua a velocità regolabile, il singolo passo e la visualizzazione delle fasi di un'istruzione;
- una traccia di esecuzione e una rappresentazione completa della RAM;
- un percorso didattico più articolato, con esperimenti eseguibili e verifiche;
- una linea del tempo e una finestra di riferimento per istruzioni e comandi del pannello.

La versione 1.2 non è un emulatore di Altair 8800, Intel 8080 o di un altro computer storico. BYTE-8 è una macchina originale e semplificata, ispirata alle interfacce e ai principi dei primi microcomputer.

## Caratteristiche principali

- CPU virtuale a 8 bit.
- RAM di 256 byte, indirizzata da `00h` a `FFh`.
- Registri A e B, registro di uscita ALU e registri di servizio PC, IR, MAR e BUS.
- Flag Zero, Carry e Negative.
- Aritmetica a 8 bit con risultato modulo 256.
- Numeri negativi rappresentati in complemento a due.
- Istruzioni per caricamento immediato e lettura dalla RAM.
- Operazioni aritmetiche, logiche e di shift.
- Salti incondizionati e condizionati.
- Assembler con etichette, commenti e direttiva `DB`.
- Disassemblaggio del codice presente in memoria.
- Editor con numerazione delle righe e segnalazione degli errori di assemblaggio.
- Pannello frontale con interruttori e lampadine per indirizzi e dati.
- Programmazione manuale della RAM, un byte alla volta.
- Esecuzione continua con quattro velocità, esecuzione istruzione per istruzione e visualizzazione dei micro-passaggi.
- Mappa RAM 16 × 16 con evidenziazione di codice, dati, cella selezionata, PC e ultima cella scritta.
- Tutorial interattivo con esercizi e salvataggio locale dei progressi.
- Programmi di esempio e linea del tempo dell'evoluzione del calcolo.

## Architettura della macchina

### Specifiche

| Componente | Descrizione |
|---|---|
| Architettura | CPU didattica a 8 bit |
| Memoria | 256 byte |
| Indirizzamento | 8 bit, da `00h` a `FFh` |
| Registri generali | A e B |
| Registro ALU | OUT |
| Program Counter | PC |
| Instruction Register | IR |
| Memory Address Register | MAR |
| Bus dati | BUS |
| Flag | Z, C, N |
| Formato istruzioni | 1 o 2 byte |
| Memoria programma/dati | Condivisa |

### Registri

| Registro | Funzione |
|---|---|
| A | Accumulatore e operando principale |
| B | Secondo operando |
| OUT | Visualizza il risultato prodotto dall'ALU |
| PC | Contiene l'indirizzo della prossima istruzione |
| IR | Contiene il codice macchina dell'istruzione corrente |
| MAR | Mostra l'ultimo indirizzo di memoria utilizzato |
| BUS | Mostra l'ultimo byte trasferito sul bus dati |
| MEM | Visualizzazione del byte contenuto nella cella RAM selezionata |

A, B e OUT sono valori a 8 bit. Anche il PC e gli indirizzi di memoria sono a 8 bit.

### Flag

| Flag | Significato |
|---|---|
| Z — Zero | Vale 1 quando il risultato dell'operazione è zero |
| C — Carry | Segnala il riporto nelle addizioni, il prestito nelle sottrazioni o il bit espulso dagli shift |
| N — Negative | Copia il bit più significativo del risultato: vale 1 quando il bit di peso 128 è acceso |

Il flag N è un'indicazione basata sul bit più significativo. Non cambia la rappresentazione binaria del dato: un byte può essere interpretato come numero senza segno da 0 a 255 oppure, in complemento a due, come numero con segno da −128 a 127.

### Aritmetica a 8 bit

I risultati vengono mantenuti su otto bit. In pratica, il valore memorizzato è il resto della divisione per 256.

Esempio:

```text
250 + 10 = 260
260 mod 256 = 4
A = 4
C = 1
```

Nelle sottrazioni, C vale 1 quando A è minore di B e quindi si verifica un prestito.

## Set di istruzioni

Le istruzioni occupano uno o due byte. Gli operandi di memoria e i salti utilizzano un indirizzo a 8 bit.

| Istruzione | Codice | Byte | Operazione |
|---|---:|---:|---|
| `LOAD A, n` | `10h` | 2 | Carica il valore immediato `n` in A |
| `LOAD B, n` | `11h` | 2 | Carica il valore immediato `n` in B |
| `LOAD A, [ind]` | `12h` | 2 | Legge dalla RAM `ind` e carica il valore in A |
| `LOAD B, [ind]` | `13h` | 2 | Legge dalla RAM `ind` e carica il valore in B |
| `ADD` | `20h` | 1 | Somma A e B; il risultato va in A |
| `SUB` | `21h` | 1 | Sottrae B da A; il risultato va in A |
| `AND` | `22h` | 1 | AND bit per bit tra A e B |
| `OR` | `23h` | 1 | OR bit per bit tra A e B |
| `XOR` | `24h` | 1 | XOR bit per bit tra A e B |
| `NOT` | `25h` | 1 | Inverte tutti i bit di A |
| `SHL` | `26h` | 1 | Sposta i bit di A di una posizione a sinistra |
| `SHR` | `27h` | 1 | Sposta i bit di A di una posizione a destra |
| `INC` | `28h` | 1 | Incrementa A di 1 |
| `DEC` | `29h` | 1 | Decrementa A di 1 |
| `STORE [ind]` | `30h` | 2 | Scrive A nella cella RAM `ind` |
| `JMP dest` | `40h` | 2 | Salta sempre all'indirizzo `dest` |
| `JZ dest` | `41h` | 2 | Salta se Z = 1 |
| `JNZ dest` | `42h` | 2 | Salta se Z = 0 |
| `JC dest` | `43h` | 2 | Salta se C = 1 |
| `HLT` | `FFh` | 1 | Arresta la CPU |

### Aggiornamento dei flag

- `LOAD` aggiorna Z e N in base al valore caricato; C non viene modificato.
- `ADD` e `SUB` aggiornano Z, C e N.
- `AND`, `OR`, `XOR` e `NOT` aggiornano Z e N e azzerano C.
- `SHL` e `SHR` aggiornano Z, C e N. C riceve il bit che esce dal registro.
- `INC` e `DEC` aggiornano Z e N; C non viene modificato.
- `STORE` e le istruzioni di salto non modificano i flag.

## Assembler

L'editor accetta una istruzione per riga. L'assembler traduce il programma in byte e lo carica nella RAM a partire dall'indirizzo `00h`.

### Numeri

Sono accettati tre formati:

```asm
LOAD A, 42       ; decimale
LOAD B, 0x2A     ; esadecimale
LOAD A, 0b101010 ; binario
```

I valori immediati e i byte di dati possono essere compresi tra −128 e 255. I valori negativi vengono convertiti in complemento a due: per esempio, `-1` viene memorizzato come `255` (`FFh`).

Gli indirizzi non possono essere negativi.

### Accesso alla memoria

Le parentesi quadre indicano che l'operando è un indirizzo di memoria:

```asm
LOAD A, 5       ; carica il numero 5
LOAD A, [5]     ; legge il contenuto della cella 5
STORE [128]     ; scrive A nella cella 128
```

### Etichette

Un'etichetta assegna un nome a un indirizzo. È utile soprattutto per i salti e per riferirsi ai dati senza calcolare manualmente la posizione della cella.

```asm
LOAD A, 3

ripeti:
DEC
JNZ ripeti

HLT
```

Le etichette non occupano memoria. Possono essere usate come destinazioni dei salti e come indirizzi nelle istruzioni che accedono alla RAM.

### Dati: `DB`

La direttiva `DB` (*Define Byte*) riserva un byte e gli assegna un valore iniziale. Non è un'istruzione eseguita dalla CPU.

```asm
LOAD A, [contatore]
INC
STORE [contatore]
HLT

contatore: DB 41
```

I dati e le istruzioni condividono la stessa RAM. L'assembler mantiene una distinzione visiva tra le celle contenenti codice e quelle dichiarate come dati.

### Commenti

Tutto ciò che segue un punto e virgola sulla stessa riga viene ignorato dall'assembler.

```asm
LOAD A, 10 ; carica dieci in A
```

### Errori

In caso di errore, l'assembler mostra un messaggio e, quando possibile, il numero della riga interessata. Tra gli errori rilevati rientrano istruzioni sconosciute, numero o tipo di operandi errati, valori fuori intervallo, etichette non definite o duplicate e programmi che superano la capacità della RAM.

## Pannello frontale

Il pannello frontale riprende la logica dei computer didattici e dei primi microcomputer programmabili tramite interruttori.

Sono presenti due gruppi di otto interruttori e otto lampadine:

- **INDIRIZZO**: gli interruttori impostano un indirizzo; le lampadine mostrano il valore del PC.
- **DATI**: gli interruttori impostano un byte; le lampadine mostrano il contenuto della cella puntata dal PC.

Un interruttore in alto vale 1, in basso vale 0. I pesi dei bit sono indicati sotto gli interruttori.

### Comandi del pannello

| Tasto | Nome | Funzione |
|---|---|---|
| `EX` | Examine | Porta il PC all'indirizzo impostato con gli interruttori INDIRIZZO |
| `EN` | Examine Next | Avanza di una cella e la mostra |
| `DE` | Deposit | Scrive il byte degli interruttori DATI nella cella puntata dal PC |
| `DN` | Deposit Next | Avanza di una cella e vi scrive il byte degli interruttori DATI |
| `RU` | Run / Stop | Avvia il programma o ferma l'esecuzione continua |
| `ST` | Single Step | Esegue una sola istruzione |
| `CK` | Clock | Mostra le fasi di esecuzione di una singola istruzione |
| `RS` | Reset | Azzera registri e flag, riporta il PC a `00h` e ripristina il programma caricato |

Il comando **Azzera RAM**, disponibile nella scheda RAM, svuota la memoria e consente di iniziare un programma manuale da zero.

Per inserire un programma manualmente:

1. Azzera la RAM.
2. Imposta l'indirizzo desiderato con gli interruttori INDIRIZZO.
3. Premi `EX`.
4. Imposta il byte con gli interruttori DATI.
5. Premi `DE` per scriverlo oppure `DN` per scriverlo e avanzare alla cella successiva.
6. Ripeti per ogni byte.
7. Premi `RS` e poi `ST` o `RU` per eseguire il programma.

I comandi di esame e deposito sono disabilitati durante l'esecuzione continua o mentre è in corso la visualizzazione dei micro-passaggi.

## Interfaccia

L'interfaccia è organizzata in tre aree principali.

### Percorso didattico

La colonna sinistra contiene il tutorial, suddiviso in tre schede per ogni lezione:

- **Leggi**: contesto storico e spiegazione del concetto.
- **Prova**: esperimento guidato sulla macchina.
- **Verifica**: domanda o esercizio interattivo.

Le lezioni completate vengono memorizzate nel `localStorage` del browser. Il progresso è quindi locale al browser e al dispositivo utilizzati.

### Macchina virtuale

La colonna centrale mostra i registri a 8 bit, i flag e il pannello frontale. Le lampadine si aggiornano in base allo stato effettivo della CPU.

Il comando `ST` esegue un'istruzione completa. `CK` ne illustra le fasi nella traccia. `RU` esegue il programma in modo continuo.

Le velocità selezionabili sono:

| Impostazione | Intervallo | Istruzioni per intervallo |
|---|---:|---:|
| Lenta | 900 ms | 1 |
| Media | 400 ms | 1 |
| Veloce | 120 ms | 1 |
| Massima | 20 ms | fino a 12 |

### Programma e memoria

La colonna destra contiene:

- **Programma**: indirizzi, byte macchina e disassemblaggio delle istruzioni.
- **Editor**: sorgente assembly, numeri di riga, assemblaggio ed esempi.
- **Traccia**: messaggi relativi alle istruzioni e alle operazioni eseguite.
- **RAM**: visualizzazione completa dei 256 byte in una griglia 16 × 16.

Nella mappa RAM i colori distinguono le istruzioni, i dati, la cella selezionata, l'indirizzo indicato dal PC e l'ultima cella scritta. Selezionando una cella si possono leggere il suo valore decimale, esadecimale e binario.

Le finestre **Istruzioni** e **Linea del tempo** forniscono rispettivamente il riferimento rapido al set di istruzioni e una cronologia sintetica della storia del calcolo.

I suggerimenti contestuali dei comandi del pannello sono disponibili al passaggio del mouse. Sui dispositivi touch si attivano con una pressione prolungata.

## Percorso didattico

Il tutorial comprende undici lezioni progressive:

1. **Il bit e il byte** — sistema binario, pesi delle posizioni e rappresentazione di un byte.
2. **I registri e l'istruzione LOAD** — registri A e B, caricamento dei valori e arresto.
3. **L'addizione e i flag** — ALU, somma e indicatori di stato.
4. **Overflow: il limite degli 8 bit** — risultati modulo 256 e flag Carry.
5. **La sottrazione e i numeri negativi** — prestito e complemento a due.
6. **Le operazioni logiche** — AND, OR, XOR e NOT.
7. **Il programma è dentro la memoria** — codice macchina, RAM, PC, fetch e decode.
8. **Il pannello frontale** — inserimento manuale di un programma byte per byte.
9. **Leggere e scrivere la RAM** — indirizzamento, LOAD da memoria, STORE e DB.
10. **Cicli e decisioni** — decrementi, etichette e salti condizionati.
11. **Un programma vero: la moltiplicazione** — moltiplicazione realizzata con addizioni ripetute e ciclo.

Gli esercizi non sono soltanto domande teoriche: molti richiedono di eseguire un programma, modificare un'istruzione, cambiare un dato o intervenire direttamente sulle lampadine virtuali.

## Esempi inclusi

L'editor mette a disposizione programmi di esempio per:

- sommare 5 e 3;
- mostrare l'overflow con 250 + 10;
- eseguire una sottrazione con risultato negativo;
- realizzare un ciclo con decremento e salto condizionato;
- leggere, modificare e riscrivere un dato in RAM;
- calcolare una moltiplicazione tramite addizioni ripetute.

I programmi sono modificabili nell'editor e possono essere assemblati nuovamente.

## Avvio

### Requisiti

- Un browser moderno con supporto a HTML5, CSS e JavaScript.
- JavaScript abilitato.

Non sono richiesti Node.js, Python, un server web, moduli o pacchetti esterni.

### Esecuzione locale

1. Scaricare `byte8-1.2.html`.
2. Aprire il file direttamente con un browser, per esempio Firefox, Chrome o Edge.
3. Usare il programma di esempio già caricato oppure selezionare un esempio nella scheda **Editor**.
4. Premere **Assembla e carica**.
5. Usare `ST` per procedere un'istruzione alla volta oppure `RU` per avviare l'esecuzione continua.

Tutto il funzionamento della CPU avviene localmente nel browser.

## Limiti del modello

BYTE-8 è un simulatore didattico, non un emulatore hardware cycle-accurate.

- La CPU è un modello software semplificato, non riproduce il comportamento elettrico di un microprocessore reale.
- `ST` esegue un'intera istruzione per volta.
- `CK` illustra cinque fasi concettuali — fetch, lettura e decodifica, esecuzione e aggiornamento — ma non simula ogni singolo ciclo di clock o trasferimento elettrico.
- Il bus, MAR e IR sono rappresentazioni didattiche dello stato dell'esecuzione.
- La macchina non implementa interrupt, stack, periferiche, input/output generico o un sistema operativo.
- Il set di istruzioni e la codifica dei byte sono specifici di BYTE-8 e non sono compatibili con Intel 8080, Z80, 6502 o altre CPU storiche.
- I progressi del tutorial sono salvati nel browser tramite `localStorage`; non vengono sincronizzati tra dispositivi.

## Tecnologie

- **HTML5** per la struttura dell'applicazione.
- **CSS3** per il layout, il pannello frontale e le visualizzazioni dei bit.
- **JavaScript vanilla** per assembler, CPU virtuale, memoria, interfaccia e tutorial.
- **localStorage** per memorizzare localmente le lezioni completate.

L'applicazione è distribuita come singolo documento HTML e non utilizza framework o dipendenze JavaScript esterne.

## Licenze

Questo programma è software libero. Il codice sorgente e i contenuti originali sono distribuiti secondo due licenze distinte:

- **Software:** [GNU General Public License v3.0 (GPL-3.0)](https://www.gnu.org/licenses/gpl-3.0.html).
- **Contenuti didattici:** [Creative Commons Attribuzione - Condividi allo stesso modo 4.0 Internazionale (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.it).

Salvo diversa indicazione, tutti i testi didattici originali, le descrizioni, le note storiche e le illustrazioni sono distribuiti secondo i termini della licenza CC BY-SA 4.0.

I materiali di terze parti rimangono soggetti alle rispettive licenze e alle relative note sul copyright.

I testi integrali delle licenze sono disponibili nei file `LICENSE` (GPL-3.0) e `LICENSE-CONTENT.md` (CC BY-SA 4.0), oltre che sui rispettivi siti ufficiali.

Il software è distribuito senza alcuna garanzia, nei limiti previsti dalla licenza applicabile.

Copyright © 2026 Alessandro Valli.

---

OFFICINA DEGLI ENIGMI · Machina N° 017 · VERSIONE 1.2.0
