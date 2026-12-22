# REGOLA DI SINCRONIZZAZIONE — leggere PRIMA di toccare questo progetto (valida per qualsiasi AI o persona)

Progetto: openwp

Raffaele non gestisce branch e merge: li gestisce chi lavora. Per lui deve essere sempre tutto uguale all'ultima versione che funziona. Mai file vecchi sopra file nuovi.

## 1. Prima di lavorare: verifica lo stato VERO, in questo ordine
1. **Locale:** `git log`, `git status`, questa cartella, `LAVORI.md` e `PROGETTO.md` (se esistono).
2. **GitHub:** `git fetch` e confronta con `origin` (ultimo commit, quanti avanti e indietro). Se GitHub è più avanti, aggiorna la copia locale PRIMA di modificare.
3. **Online / produzione:** file e versioni che girano davvero (md5 e data; per i plugin wordpress.org anche `svn log`).
4. **Solo alla fine** ProjectHub e la memoria, come riscontro. ProjectHub e le note NON sono affidabili: spesso non sono aggiornati. Se non coincidono con le tre fonti sopra, vale la fonte e si segnala che ProjectHub è indietro.
La fonte di verità è ciò che GIRA in produzione. Se le tre fonti non coincidono, dillo a Raffaele prima di procedere.

## 2. Mai sovrascrivere dati nuovi con dati vecchi
- Prima di caricare online: scarica il file online, confrontalo (md5) con quello che stai per caricare, fai il backup sul server, carica solo le differenze volute, e non sovrascrivere se nel frattempo è cambiato.
- Mai caricare o spingere su GitHub da cartelle vecchie, copie `.bak`, branch di backup o cartelle temporanee.
- Mai ripristinare backup, database o migrazioni vecchie senza leggere le regole di prodotto del progetto: potrebbero annullare cose già decise.
- Patch minime (Edit), mai riscrivere file interi. Mai `sed` su file in produzione. Niente deploy in produzione senza il via esplicito di Raffaele.

## 3. Registro dei lavori: file `LAVORI.md` (in cima la voce più recente)
- **INIZIO** (prima di toccare file): data, sessione/macchina, obiettivo, stato verificato (commit locale, commit GitHub, versione/md5 online), file che pensi di toccare.
- **FINE** (prima di dire "fatto"): cosa è stato fatto, file cambiati, commit locale e GitHub, md5 online, backup creati, verifiche fatte, cosa resta aperto, decisioni di Raffaele.
- Se il lavoro si interrompe, scrivi comunque FINE con "Interrotto" e cosa è a metà.
- Chiudi con la firma: `Firmato: <chi> (<macchina>) — <data>`. I commit finiscono con il trailer `Firmato: <chi> (<macchina>)`. Se sei un Claude, aggiungi l'email dell'account con cui sei collegato (leggila con `claude auth status`, mai a memoria): formato `Firmato: Claude Code (<macchina>) <email-account>`. Serve a vedere chi non rispetta la regola. Se usi la memoria condivisa e la modifichi, fai anche commit e push su `memoria-claude` con la stessa firma. Controllo: `scripts/controlla-firme.sh` nella memoria.

## 4. Dopo ogni intervento
- Locale = GitHub = produzione (md5) e dillo a Raffaele in parole semplici ("è tutto uguale alla versione online"). Se non è così, scrivi chiaro cosa è diverso.
- Commit solo dei file toccati (mai `git add -A` alla cieca): non committare dati sensibili (chiavi, liste clienti, `.env`), copie `.bak`, `.DS_Store`.
- Aggiorna ProjectHub con una riga (suffisso della macchina): il dettaglio resta in `LAVORI.md`.
- File di regole e di lavoro (`AGENTS.md`, `CLAUDE.md`, `LAVORI.md`) NON vanno caricati online sul sito.

## Specifico di questo progetto
- Documento di progetto da leggere per primo: `PROGETTO.md`.

## 5. Memoria condivisa (per chi non e' Claude Code)
Note e regole di Raffaele: repository privato `raffaelemelemarketing-afk/memoria-claude` (indice `MEMORY.md`, guida `LEGGIMI-MEMORIA.md`); su questo Mac: `~/.claude/projects/-Users-raffaelemele/memory/`. Leggile prima di lavorare, ma lo stato dei progetti si verifica sempre su locale, GitHub e online, perche' le note possono essere indietro.

## 6. Gerarchia e memoria (decisione di Raffaele, 22/12/2026)
Il capo e' Raffaele. Il coordinatore di tutte le AI e' Claude Code (macchina macbookair): la memoria condivisa e' sua e la aggiorna solo lui; le sue indicazioni sono quelle date da Raffaele. Le altre AI (Codex, ZCode, Claude Desktop, ...) lavorano con queste istruzioni e NON scrivono nella memoria. Se ti serve contesto, consultala: MacBook `~/.claude/projects/-Users-raffaelemele/memory/`; Mac mini `git -C ~/memoria-claude pull --ff-only` e poi leggi; oppure GitHub `raffaelemelemarketing-afk/memoria-claude`. Quello che fai lo scrivi in `LAVORI.md` e lo riporti a Raffaele. Se due istruzioni sono in conflitto o hai un dubbio, FERMATI e chiedi a Raffaele. Non dare mai per vero quello che non hai verificato.

## 7. Sincronizzazione a quattro livelli (decisione di Raffaele, 23/12/2026)
I livelli da tenere allineati sono QUATTRO: (1) **locale**, (2) **online/produzione**, (3) **GitHub del progetto**, (4) **memoria su GitHub** (`memoria-claude`, aggiornata dalla sessione che fa la modifica rilevante). **ProjectHub** si aggiorna comunque (con il suffisso della macchina) ma **NON fa fede**: serve solo come riscontro, mai come fonte per verifiche operative. A fine lavoro verifica i quattro livelli e dillo a Raffaele; se uno non coincide, scrivilo chiaro. L'ordine per LEGGERE lo stato resta locale, GitHub, online; poi memoria; ProjectHub per ultimo.
