[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)

# TELNET FILTER

**Apri automaticamente i collegamenti TELNET con PuTTY, anche quando utilizzano porte TCP personalizzate.**

TELNET FILTER è una piccola utility sviluppata in Windows Batch che consente di associare i collegamenti `telnet://` al software PuTTY.

Windows può essere configurato per aprire automaticamente i collegamenti TELNET con PuTTY. Tuttavia, quando viene avviato direttamente attraverso questa associazione, PuTTY non gestisce correttamente gli URL TELNET che utilizzano porte TCP diverse da quella standard.

TELNET FILTER risolve questo problema agendo da intermediario tra Windows e PuTTY.

## Funzionalità

- Gestione automatica dei collegamenti `telnet://`.
- Estrazione dell'indirizzo HOST e della porta TCP dall'URL.
- Avvio automatico di PuTTY con i parametri di connessione corretti.
- Supporto per porte TCP personalizzate, oltre alla tradizionale porta 23.
- Utilizzo automatico della porta 23 quando non viene specificata.
- Registrazione dei tentativi di connessione in un file CSV.
- Gestione degli errori in caso di HOST non specificato o PuTTY non rilevato.

## Requisiti

- Microsoft Windows.
- PuTTY installato sul computer.
- Possibilità di modificare il Registro di sistema di Windows per registrare il gestore del protocollo TELNET.

## Struttura del progetto

Il pacchetto contiene due file:

| File | Descrizione |
|---|---|
| `TELNET FILTER.REG` | Registra TELNET FILTER come gestore dei collegamenti TELNET. |
| `TELNET FILTER.BAT` | Analizza l'URL e avvia PuTTY. |

## Installazione

### 1. Installa PuTTY

Scarica e installa PuTTY dal sito ufficiale:

https://www.putty.org/

### 2. Crea la directory di lavoro

Crea la seguente directory:

```text
C:\BATCH SCRIPT
```

### 3. Scarica TELNET FILTER

Scarica l'archivio ZIP direttamente dalla pagina delle release GitHub:

[Scarica TELNET FILTER](https://github.com/USERNAME/REPOSITORY/releases/latest)

Estrai il contenuto dell'archivio e copia entrambi i file all'interno di:

```text
C:\BATCH SCRIPT
```

### 4. Registra il protocollo TELNET

Esegui il file:

```text
TELNET FILTER.REG
```

Conferma la richiesta dell'Editor del Registro di sistema per importare le informazioni contenute nel file.

Da questo momento Windows utilizzerà `TELNET FILTER.BAT` per gestire i collegamenti TELNET.

La modifica ha effetto immediato e non richiede il riavvio del computer.

## Come funziona

Quando fai click su un collegamento TELNET, Windows avvia lo script Batch passandogli l'intero URL come parametro.

Ad esempio:

```text
telnet://bbs.undercurrents.io:8088/
```

Lo script estrae l'indirizzo del server e la porta:

```text
HOST: bbs.undercurrents.io
PORT: 8088
```

Successivamente avvia PuTTY utilizzando il comando seguente:

```bat
"C:\Program Files (x86)\PuTTY\putty.exe" -telnet bbs.undercurrents.io -P 8088
```

In questo modo PuTTY può stabilire connessioni TELNET anche con server che utilizzano porte non standard.

## Registro delle connessioni

TELNET FILTER crea automaticamente un file CSV nel quale vengono registrati i tentativi di connessione.

Percorso del file:

```text
C:\BATCH SCRIPT\TELNET FILTER.CSV
```

Il file CSV contiene i seguenti campi:

| Campo | Descrizione |
|---|---|
| DATE | Data del tentativo di connessione |
| TIME | Ora del tentativo di connessione |
| HOST | Indirizzo del server di destinazione |
| PORT | Porta TCP di destinazione |

Esempio:

```csv
DATE,TIME,HOST,PORT
13/04/2025,19:13:56,sdf.org,23
13/04/2025,19:14:02,bbs.erb.pw,23
```

## Gestione degli errori

TELNET FILTER gestisce principalmente due condizioni di errore:

- **HOST IS NOT SPECIFIED** — non è stato possibile ricavare un indirizzo HOST valido dall'URL ricevuto.
- **PuTTY IS NOT INSTALLED** — PuTTY non è stato trovato nella directory di installazione prevista.

Se PuTTY non viene rilevato, lo script apre automaticamente il sito ufficiale del programma.

## Dettagli di configurazione

La configurazione fornita presuppone che PuTTY sia installato nel seguente percorso:

```text
C:\Program Files (x86)\PuTTY\putty.exe
```

Il file REG e lo script Batch utilizzano i percorsi definiti nella configurazione originale del progetto. Se modifichi la directory di installazione, dovrai aggiornare anche i percorsi corrispondenti.

## Licenza

CC BY-NC-SA 4.0

## Articolo originale

[Apriamo un link TELNET con PuTTY — Il Favoloso Mondo di Leo](https://ilfavolosomondodileo.wordpress.com/2025/04/14/apriamo-un-link-telnet-con-putty/)

---

[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)
