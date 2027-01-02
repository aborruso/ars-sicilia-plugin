# LOG

## 2027-01-02 - release v0.1.5

- Estensione ricostruita dal clone del catalogo alla 2027.1.1 (PR #2750). Skill invariata, lo zip del plugin è lo stesso della v0.1.4.
- Prova in WSL con i `.exe` del bundle: il server MCP elenca 56 strumenti, la CLI sull'interrogazione 18/1060 riporta `nota` con la scheda non letta. macOS non provato e installazione in Claude Desktop da fare.

## 2026-12-31 - release v0.1.4

- Estensione ricostruita dal clone del catalogo alla 2026.12.4 (PR #2739 e #2746): per la prima volta la versione del bundle è senza suffisso.
- Skill: la commissione si può indicare anche con il numero romano o la cifra (`"I"`, `"1"`); tolta la nota che diceva il contrario. Lo zip del plugin cambia.
- Prova in WSL con i `.exe` del bundle, via MCP: 56 strumenti; `risoluzioni_cerca` con `"I"`, `commissioni_sommari` con `"VI"` e `biblioteca_multimediali` rispondono. macOS non provato e installazione in Claude Desktop da fare.

## 2026-12-29 - versione del bundle senza suffisso dal rilascio

- `scripts/build-mcpb.sh` aggiunge `-local.<sha>` solo se il sorgente non coincide con il commit del rilascio (nota della issue #1). Provato il calcolo della versione: albero del catalogo → `2026.12.2`; repo personale, file modificato, file nuovo → con suffisso. Vale dalla prossima release: la v0.1.3 resta `2026.12.2-local.4c4801d`. Per avere la versione pulita il bundle va costruito dal clone del catalogo.

## 2026-12-29 - release v0.1.3

- Estensione ricostruita dall'albero del catalogo alla 2026.12.2 (PR #2733): `2026.12.2-local.4c4801d`, dove il commit è di `printing-press-library`, non del repo della CLI.
- Skill aggiornata: `permalink` arriva già da ricerche, `ddl_iter` e `legge_cronologia`, senza passare da `ddl_get`; `ddl_iter` accetta `data` per i ddl distinti con lo stesso numero. Lo zip del plugin cambia.
- Prova in WSL con i `.exe` del bundle, via MCP: `ddl_iter` 1251 e 1145, `ddl_get` 1251, `interrogazioni_cerca`, `legge_cronologia` 26/2024 rispondono con `permalink`. macOS non provato e installazione in Claude Desktop da fare.

## 2026-11-08 - release v0.1.2

- Estensione ricostruita dal sorgente della CLI 2026.11.2 (PR #2439 del catalogo): `2026.11.2-local.f853ee0`. Skill invariata, lo zip del plugin è lo stesso.
- Prova in WSL con i `.exe` del bundle: `version` dà 2026.11.2, `novita --csv` 25 righe senza `map[`, `commissione dossier 5 --legisl 18 --select titolo` 115 titoli senza avvisi, il server MCP elenca 56 strumenti. macOS non provato e installazione in Claude Desktop da fare.

## 2026-11-07 - release v0.1.1

- Estensione ricostruita dal sorgente della CLI 2026.11.1 (PR #2436 del catalogo): `2026.11.1-local.373f24a`. Skill invariata, quindi lo zip del plugin è lo stesso di v0.1.0.
- Prova in WSL con i `.exe` del bundle: `version` dà 2026.11.1, il caso Giambona con `--limit 24` dà 24 righe e `totale: 24`, il server MCP elenca 56 strumenti. macOS non provato e installazione in Claude Desktop non rifatta.

## 2026-10-11 - prove nell'interfaccia unica e link nelle risposte

- Chat e Cowork ora sono un'unica interfaccia (annuncio Anthropic del 2026-09-16). Prova su Windows: gli strumenti dell'estensione funzionano sia nelle domande brevi sia in un task lungo che crea un Claude Docs (42 `tools/call` al server `ARS Sicilia` tra le 21:04 e le 21:18). La skill si carica se la nomini («Loaded skill ars-sicilia») e poi guida le chiamate: `ddl_get`, `ddl_iter`, `novita`, `commissioni_sommari`, `commissioni_convocazioni`. Non provato: se si attiva da sola, senza essere nominata.
- I log di Claude Desktop stanno in `AppData\Local\Claude\Logs`, non più in `Roaming\Claude\logs`. Non registrano il nome dello strumento chiamato né le skill caricate.
- Skill: nuova sezione «Come presentare la risposta». Nelle prove la colonna Fonte delle tabelle aveva solo etichette e i link stavano tutti in fondo. Ora ogni riga porta il suo link. L'`url` degli eventi di `ddl_iter` (`icaro/doc...jsp?icaQueryId=1`) vale solo per la sessione: si usa il `permalink` di `ddl_get`. L'URL delle convocazioni (`/bd/convocazioni/results/<id>`) contiene l'id del documento ed è stabile: riaperto dopo ore risponde 200 sulla stessa convocazione.
- Prova in Claude Desktop (modalità Auto) con lo zip del plugin aggiornato: ogni riga della tabella ha il suo link nella colonna Fonte (scheda ddl, sommari 126/132/133/137, convocazione 155) e il link «scheda ddl» è il permalink `icaro/default.jsp?icaDB=221&icaQuery=docno(9336)`. Nella risposta precedente, prima della modifica, la colonna aveva solo etichette.

## 2026-10-11 - pubblicato

- Repo pubblico https://github.com/aborruso/ars-sicilia-plugin, release v0.1.0 con `ars-sicilia.mcpb` (estensione, `2026.9.7-local.3911710`) e `ars-sicilia-plugin.zip`.
- Marketplace verificato da GitHub in una configurazione di Claude Code temporanea: `marketplace add aborruso/ars-sicilia-plugin` e `install ars-sicilia@ars-sicilia` riescono, inventario `Skills (1) ars-sicilia`.
- Da rifare quando la PR #2309 sarà mergiata: ricostruire il bundle dalla release del catalogo e pubblicare una v0.1.1.
- Aperta la issue #1 per tracciare l'aggiornamento dopo il merge di mvanhorn/printing-press-library#2309. Annotato anche che `scripts/build-mcpb.sh` aggiunge sempre il suffisso `-local.<sha>`, mentre il commento lo dice condizionale.

## 2026-10-11 - prima versione, solo locale

- Repo separato dalla CLI: dentro la CLI il packager del catalogo copierebbe le cartelle del plugin nelle PR.
- Due pezzi: il plugin (skill in italiano) e il bundle `ars-sicilia.mcpb` per Claude Desktop. La chat di Desktop ignora i server locali dichiarati in un plugin, mentre un'estensione `.mcpb` la raggiunge.
- Il server MCP lancia la CLI per eseguire gli strumenti e la cerca prima accanto a sé: il bundle porta entrambi i binari in `bin/`. Verificato in ambiente pulito (`env -i`, HOME vuota, PATH senza la CLI): `ddl_get`, `ddl_iter`, `novita`, `commissioni_sommari`, `leggi_cerca`, `legge_cronologia`, `risoluzioni_cerca`, `ddl_firmatari`, `deputato_profilo` rispondono.
- Cross-compilazione senza cgo (SQLite di modernc). macOS universale con `makefat` (arm64 + x86_64, verificato con `file`); su Windows Desktop aggiunge `.exe` da solo, quindi un solo bundle copre le due piattaforme. 38 MB compresso.
- Superficie MCP più povera della CLI: `leggi_get` senza `anno`, `risoluzioni_get` senza `commissione`, `ddl_cerca` senza `numero`. La skill indirizza alle ricerche che li hanno. Gli strumenti che leggono il database locale (`sql`, `search`, `ddl_drift`, `workflow_status`, `import`) restano fuori: senza sync non c'è database.
- Le viste composte (`ddl_iter`, `legge_cronologia`, `deputato_profilo`, ...) prendono gli argomenti posizionali in un unico campo stringa `args`.
- `claude plugin validate` passa su plugin e marketplace. macOS non provato.
- Prova in Claude Code (`claude -p --plugin-dir`, server del bundle in versione Linux): sul ddl 1018 chiama `ddl_iter` con `args: "18 1018"` e risponde in 3 turni. Da questa shell va lanciato con `env -u ANTHROPIC_API_KEY`, altrimenti usa una chiave API senza credito.
- Prova su Windows, chat di Claude Desktop: estensione installata da Settings > Extensions > Install Extension (il doppio clic sul `.mcpb` non apre l'installazione: l'estensione del file non è associata a Claude), plugin caricato come zip. Sul ddl 1018 usa lo strumento, rileva che la scheda iter è ferma al 22 aprile e integra dai sommari della VI Commissione le sedute del 30/06 e dell'08/07/2026.
