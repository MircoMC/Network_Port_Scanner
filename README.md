# Professional Port Scanner (Java)

Un semplice **port scanner con interfaccia grafica** scritto in Java, in grado di scansionare un indirizzo IP su un intervallo di porte, rilevare quali sono aperte e provare a identificare il servizio/protocollo in ascolto tramite banner grabbing e fingerprinting.

## Caratteristiche

- **Interfaccia grafica (Swing)**: inserisci IP/host target, range di porte, timeout e numero di connessioni parallele; avvia la scansione e visualizza i risultati in tempo reale.
- **Range di porte configurabile**: non più fisso a 1–8080, ora impostabile liberamente da GUI (1–65535).
- **Timeout configurabile**: utile per adattare la scansione a LAN (timeout basso) o host su internet (timeout più alto).
- **Limite di connessioni parallele**: un `Semaphore` limita quante connessioni sono aperte contemporaneamente (default 200), per evitare di generare traffico eccessivo o essere bloccati da firewall/rate-limiter durante scansioni verso host remoti.
- **Validazione dell'input**: controllo di IP/hostname (con risoluzione DNS preventiva), range di porte e valori numerici prima di avviare la scansione.
- **Barra di progresso**: mostra in tempo reale quante porte sono state già testate rispetto al totale.
- **Pulsante "Ferma"**: interrompe una scansione in corso (best-effort, tramite `shutdownNow()` sull'executor).
- **Esportazione risultati**: pulsante "Esporta Risultati" per salvare l'elenco delle porte aperte in un file di testo tramite `JFileChooser`.
- **Scansione concorrente ad alte prestazioni**: usa i **Virtual Thread** di Java (Project Loom) tramite `Executors.newVirtualThreadPerTaskExecutor()`, permettendo di lanciare molte connessioni in parallelo con overhead minimo (limitate dal semaforo di cui sopra).
- **Fingerprinting dei servizi**: per ogni porta aperta, un sistema a "prober" tenta di identificare il servizio in esecuzione:
  - **HTTP/HTTPS** (`HttpProber`): porte 80, 443, 8080, 5357 — invia una richiesta `GET /` e legge l'header `Server:`.
  - **Windows/SMB** (`WindowsProber`): porte 135, 139, 445 — identifica MSRPC, NetBIOS, SMB.
  - **Database SQL** (`SqlProber`): porte 3306 (MySQL/MariaDB), 5432 (PostgreSQL) — analizza l'handshake iniziale per estrarre la versione del server.
  - **SSH** (`SshProber`): porta 22 — legge la banner string `SSH-*`.
  - **FTP** (`FtpProber`): porta 21 — legge il banner di benvenuto `220 ...`.
  - **SMTP** (`SmtpProber`): porta 25 — legge il banner di benvenuto `220 ...`.
  - **Telnet** (`TelnetProber`): porta 23 — cattura il primo prompt/banner inviato dal demone.
  - **Banner generico** (`DefaultBanner`): fallback per qualsiasi altra porta, cattura un eventuale banner spontaneo inviato dal server.

Tutti i messaggi (compresi errori/timeout) ora vengono mostrati **solo** nella GUI, non più sparsi tra console e finestra.

## Struttura del progetto

| File | Ruolo |
|---|---|
| `Main.java` | Entry point, costruisce la GUI Swing e avvia la scansione su un Virtual Thread dedicato |
| `PortWorker.java` | `Runnable` eseguito per ogni singola porta: apre la connessione TCP e delega il fingerprinting ai prober |
| `ObjectProbers.java` | Interfaccia comune a tutti i prober (`match(port)` + `op(socket, ip, port)`) |
| `HttpProber.java` | Prober per servizi web |
| `WindowsProber.java` | Prober per servizi Windows/SMB |
| `SqlProber.java` | Prober per database MySQL/MariaDB e PostgreSQL |
| `SshProber.java` | Prober per servizi SSH |
| `FtpProber.java` | Prober per servizi FTP |
| `SmtpProber.java` | Prober per servizi SMTP |
| `TelnetProber.java` | Prober per servizi Telnet |
| `DefaultBanner.java` | Prober di fallback (banner grabbing generico) |

## Come funziona

1. L'utente inserisce IP/host target, range di porte, timeout e numero massimo di connessioni parallele, poi clicca su **"Avvia Scansione"**.
2. L'input viene validato (numeri interi validi, range di porte coerente, host risolvibile via DNS).
3. Viene avviato un Virtual Thread "coordinatore" che crea un `ExecutorService` con un Virtual Thread per ogni porta del range scelto.
4. Ogni `PortWorker`:
   - acquisisce un permesso da un `Semaphore` condiviso (per limitare le connessioni simultanee);
   - prova ad aprire una `Socket` TCP verso `ip:port` con il timeout impostato;
   - se la connessione riesce, scorre la lista dei prober e usa il primo il cui `match(port)` restituisce `true`;
   - il prober esegue l'operazione specifica (richiesta HTTP, lettura banner, ecc.) e restituisce una stringa descrittiva o `null`;
   - il risultato viene aggiunto alla lista condivisa dei risultati e stampato nella `JTextArea` tramite `SwingUtilities.invokeLater`;
   - al termine (porta aperta o chiusa) rilascia il permesso e aggiorna la barra di progresso.
5. Le porte chiuse (connessione rifiutata/timeout) vengono ignorate silenziosamente per non intasare il log.
6. Il pulsante **"Ferma"** chiama `shutdownNow()` sull'executor per interrompere la scansione in corso (best-effort).
7. Il pulsante **"Esporta Risultati"** salva l'elenco delle porte aperte trovate in un file di testo scelto dall'utente.

## Requisiti

- **Java 21+** (necessario per i Virtual Thread stabili, `Thread.ofVirtual()` e try-with-resources su `ExecutorService`).

## Compilazione ed esecuzione

```bash
javac *.java
java Main
```

## Note e limiti attuali

- L'interruzione della scansione (`shutdownNow()`) è **best-effort**: alcuni Virtual Thread bloccati su una `connect()` potrebbero impiegare fino al timeout impostato prima di fermarsi davvero.
- Nessun fingerprinting per DNS (porta 53, prevalentemente UDP) o RDP (porta 3389, richiede un pacchetto X.224 iniziale non implementato): queste porte, se aperte, ricadono sul `DefaultBanner` generico.
- Nessuna gestione esplicita di IPv6 (dovrebbe comunque funzionare tramite `InetAddress`/`Socket`, ma non è stata testata).
- L'esportazione produce un file di testo semplice (una porta aperta per riga); non è ancora disponibile un formato CSV strutturato con colonne separate (porta, protocollo, banner).
- I permessi del `Semaphore` regolano solo il numero di connessioni *aperte* in un dato istante: con range di porte molto ampi vengono comunque creati altrettanti Virtual Thread (leggeri, ma non a costo zero) in coda.
