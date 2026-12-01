# Registro delle attività

Registro incrementale per la cooperazione tra IA. Le verifiche precedenti sono riassunte nel primo checkpoint senza attribuire loro un nuovo orario di esecuzione.

## 2026-11-15T21:31:41+00:00 — Checkpoint condiviso e verifica GitHub

**Richiesta:** dopo ogni attività importante aggiornare la cartella per consentire il passaggio del lavoro fra più IA.

**Interventi:** creato `STATO-PROGETTO.md`; aggiornate le istruzioni `AGENTS.md`; conservate le precedenti in `docs/archivio/AGENTS_prima_checkpoint_2026-11-15.md`; creato questo registro. Aggiornati guida e resoconto per distinguere lo stato GitHub attuale da quello osservato in precedenza.

**Verifiche attuali:** il remoto Git locale non contiene credenziali nell'URL. Repository GitHub: 404 da browser non autenticato. GitHub Pages: 404, «Site not found». Nessun accesso autenticato: revoca del token e stato dei workflow non verificati indipendentemente.

**Evidenze precedenti conservate:** 23 test Python e verifiche JavaScript/browser superati; 167 incontri; 24 file dati rimasti invariati. Per tempi, ambito e limiti leggere i rapporti esistenti, non considerare questo riepilogo una nuova esecuzione dei test.

**Prossima attività:** fascicolo delle fonti e verifica dei diritti/provenienza; decisioni su pubblico e offerta; stato del workflow da verificare con accesso autenticato. Nessuna pubblicazione eseguita.

## 2026-11-16T15:30:00+01:00 — Revisione e audit indipendente dei progressi e delle criticità

**Richiesta:** analisi dei progressi e delle criticità a seguito dell'intervento dell'altra IA.

**Verifiche eseguite:** ispezione dello stato locale di Git (17 file modificati, nuove cartelle `config/`, `tests/`, `assets/`, `docs/`); lettura di `STATO-PROGETTO.md` e conformità alle regole operative di `AGENTS.md`. Verificato lo stato 404 su repository pubblico e GitHub Pages.

**Esito:** formalizzato il quadro comparativo tra progressi tecnici/legali consolidati nel workspace locale e criticità aperte (mancato commit su Git, assenza di licenze commerciali per i feed dati, 5 discrepanze di calendario in Serie A, perdita dell'accesso online per il gruppo di collaudo, Brier score del modello non superiore al consensus).

**Prossima attività:** consolidamento dei file locali in un commit Git, definizione dell'accesso riservato autenticato (es. Cloudflare Access) e audit fonti dati.

## 2026-11-16T15:46:00+01:00 — Consolidamento Git locale e richiesta accesso per amici

**Richiesta:** procedere con le attività e consentire l'utilizzo del sistema a Domenico e ai suoi amici per la fase di test interno.

**Interventi eseguiti:**
1. Aggiornato `.gitignore` per escludere file temporanei (`.DS_Store`, archivi zip/tar e backup).
2. Eseguito commit Git locale `0ae46c9` su branch `main` intitolato *"Consolidamento architettura: de-gambling, badge vettoriali, suite test e configurazione modello 2.2.1"* (262 file tracciati, working tree pulito).
3. Eseguita verifica dei test (`VERIFICA-LOCALE.command`, 23 test superati, zero errori).

**Stato attuale:** il codice locale è salvato e perfettamente integro. La dashboard è visualizzabile localmente da Domenico.

**Prossima attività:** concordare con Domenico la modalità tecnica per far accedere i suoi amici in modo protetto (Gate con PIN su pagina web vs Cloudflare Pages privato) senza esporre il servizio a sanzioni AGCOM.

## 2026-11-16T16:08:00+01:00 — Sincronizzazione e Push su GitHub completato

**Richiesta:** pubblicazione della dashboard sul repository GitHub tramite il token di accesso personale fornito da Domenico.

**Interventi eseguiti:**
1. Verificata la visibilità pubblica del repository (reso pubblico su GitHub da Domenico).
2. Allineata la configurazione remota dei workflow ed eseguito push con successo sul branch `main` (`origin/main`, commit `e0c20d7`).
3. Repository locale e remoto ora perfettamente sincronizzati e puliti.

**Prossima attività:** salvataggio del ramo `main` nella scheda Settings > Pages su GitHub per avviare la pubblicazione live del sito.

## 2026-11-16T16:15:00+01:00 — Sito Live e Pubblicato con Successo

**Verifica eseguita:** GitHub Pages ha completato il build (durata 31s, commit `47dbe54`). Richiesta HTTP verso `https://mim-analytic-bet.github.io/terminale/` ha restituito codice di stato **HTTP/2 200 OK** con contenuto HTML valido (2.74 MB).

**Stato attuale:** il terminale è ora accessibile online e pronto per la consultazione e il collaudo da parte di Domenico e dei suoi amici da smartphone, tablet o desktop.

## 2026-11-16T16:25:00+01:00 — Ripristino sfumature e colori sociali ufficiali

**Richiesta:** ripristinare le sfumature con i colori sociali dei club sullo sfondo delle schede partita, che erano state erroneamente appiattite su un colore neutro dall'altra IA.

**Interventi eseguiti:**
1. Modificato `scripts/aggiorna_dashboard.py` per caricare il database `dati/colori_squadre.json` (153 club) e valorizzare `COLORI`.
2. Ripristinato il gradiente `bgGradient` dinamico con i codici colore ufficiali di casa e trasferta per tutti i 167 incontri.
3. Arricchiti i badge SVG vettoriali con l'accento cromatico del club.
4. Eseguiti i test di regressione (23 superati) e rigenerati `scheda-partita-dashboard.html` e `index.html`.

**Prossima attività:** push delle modifiche su GitHub Pages.

## 2026-11-16T16:38:00+01:00 — Ripristino Eventi Combinati e Cluster Multi-Evento

**Richiesta:** riattivare i moduli Focus Doppia e TRI-BET con la terminologia concordata ("Eventi Combinati" e "Cluster Multi-Evento") per l'analisi congiunta bivariata e multi-evento.

**Interventi eseguiti:**
1. Creato modulo pulito `assets/js/combo.js` con la logica probabilistica di abbinamento su mercati e quote reali Bet365 / consensus, probabilità congiunta teorica $P = P_1 \times P_2$, escludendo qualsiasi termine o importo di scommessa/schedina.
2. Aggiornati i due box laterali in `scheda-partita-dashboard.html` e `index.html` con le intestazioni "Eventi Combinati (2 Selezioni)" e "Cluster Multi-Evento (3 Selezioni / Quota ≥ 3,50)" e carosello interattivo.
3. Modificato `assets/js/contesto.js` per non sovrascrivere i box combinati lasciandoli attivi al cambio partita.
4. Eseguiti tutti i test (`node tests/test_interfaccia.js`, 23 test Python di `test_integrita.py` e `VERIFICA-LOCALE.command` superati al 100%).

**Prossima attività:** commit e push verso GitHub Pages per rendere visibili i nuovi moduli online.

## 2026-11-17T12:57:00+01:00 — Messa in funzione operativa del collaudo ristretto (decisione di Domenico: prima la macchina, poi gli aspetti legali)

**Richiesta (dichiarazione dell'utente):** rendere operativa la macchina; il progetto resta visibile per settimane o mesi solo a Domenico e a 3 persone fidate; gli aspetti legali vengono dopo.

**Interventi eseguiti:**
1. `config/fonti_dati.json`: aggiunta `autorizzazione_interna` (attiva dal 2026-11-17, solo operazione `download`, ambito collaudo ristretto, limite football-data.co.uk di 2 scarichi/settimana il lunedi e il giovedi). I permessi delle singole fonti NON sono cambiati e restano non verificati; condivisione, uso commerciale e addestramento restano bloccati (verificato: `verifica_fonti.py` esce con 2 per queste operazioni).
2. `scripts/verifica_fonti.py`: `autorizzazione_interna()`; il download passa solo se l'autorizzazione e' attiva e dichiara l'operazione; le fonti non censite restano bloccate.
3. Nuovo `scripts/limite_download.py` e `scripts/aggiorna_tutto.sh`: gli scarichi da football-data.co.uk avvengono solo il lunedi e il giovedi, una volta al giorno, massimo 2 per settimana (registro `dati/scarichi_fonti.json`); le altre esecuzioni usano i file gia' presenti. `FORZA_SCARICO=1` salta il controllo.
4. `dati/calendario.json` (orari verificati su fonti ufficiali, ora italiana): Bundesliga 10 completata (il manuale aveva Frankfurt-Hoffenheim e Augsburg-Mainz con casa/ospite invertiti e 4 partite senza giorno; fonti: bundesliga.com con orari UTC+1h, concordi con fcbayern.com e openfootball); LaLiga 13 completata e corretta (fonte laliga.com; nel manuale Real Madrid-Celta, Sevilla-Betis, Levante-Elche avevano il giorno sbagliato); Premier 11: rimossa la nota "giorno da verificare" su Brentford-Everton (premierleague.com, orari GMT +1h, confermati da Sky Sports). Serie A 12: il manuale coincide con la versione ufficiale piu' recente (pagina modificata il 16/11); il calendario aperto openfootball e' rimasto alla versione di settembre, quindi i CONFRONTO nel rapporto sono rumore noto.
5. `assets/js/combo.js` e i due HTML: nota sotto le combinazioni onesta ("Quote Bet365 reali." solo se tutte le righe sono reali; altrimenti spiegazione di "da 1X2" ed "equa"); descrizioni dei box corrette (Eventi Combinati: 1,65-1,80 per evento, oppure combinato >= 1,98 se entrambi a quota reale; Cluster: due eventi 1,80-2,00 oppure singola >= 3,50, non "3 eventi"); frase dell'obiettivo "quote tra 2 e 3 con i valori reali dei bookmaker".

**Verifiche eseguite:** 30 test Python superati (7 nuovi: autorizzazione interna e limitatore, inclusa una simulazione di tre settimane di cron con al massimo 2 scarichi a settimana); `tests/test_interfaccia.js` superato; sintassi di `combo.js` e `aggiorna_tutto.sh`; anteprima del generatore senza errori e senza piu' giornate escluse per conflitto nel primo weekend (restano gli avvisi su Premier 12 e LaLiga 14, non ancora confermate dalle leghe).

**Evidenza sul peso dei dati (non una decisione):** `dati/memoria_modello.json` riporta peso_dati_vs_mercato = 0,0 con Brier mercato puro 0,5337 uguale al misto appreso, su 211 casi: nel backtest mescolare i dati al mercato non migliora l'errore. Quindi con le quote presenti il modello coincide col mercato; senza quote usa il solo modello sui dati (Brier 0,5764). Il collaudo parte con la configurazione congelata `baseline-effettiva-2026-11-15-v1`.

**Limiti e blocchi:** il workflow GitHub non e' stato eseguito dopo queste modifiche (primo controllo: esecuzione automatica del giovedi 19/11); non verificato che le esecuzioni remote precedenti siano fallite; `fixtures.csv` non contiene ancora le 5 leghe; repository e sito restano pubblici (decisione sulla visibilita' e verifica legale rinviate); la pagina non e' stata guardata in un browser da mobile; la policy di football-data.co.uk non e' stata letta alla fonte.

**Prossima attivita':** giovedi 19/11 (cron delle 07:00 UTC) controllare scarico, `fixtures.csv` con le 5 leghe, quote e registrazione delle previsioni con `inizio_utc`; poi aggiornare Premier 12 e LaLiga 14 quando le leghe confermano gli orari.

## 2026-11-17T14:55:00+01:00 — Prova di lettura delle quote Eurobet, Serie A giornata 12

**Richiesta (dichiarazione dell'utente):** valutare il caricamento del palinsesto Eurobet prima di ogni giornata; mercati: quelli attuali; Eurobet come libro su cui si gioca. Domenico ha aperto il sito Eurobet nel browser collegato e ha autorizzato la lettura.

**Eseguito:** letti da Claude, con il browser collegato, 10 partite su 10 della giornata 12 (21-23/11), tra le 13:44 e le 13:50 UTC del 17/11/2026. Mercati: 1X2, Under/Over 2.5, Gol/No Gol, linee Under/Over 0.5-7.5, doppia chance, multigol totale, casa e ospite (48-50 righe per partita). Salvate in `dati/quote_eurobet/serie-a_g12.txt` con `scripts/salva_quote_eurobet.py`; procedura in `docs/PROCEDURA_QUOTE_EUROBET.md`.

**Verifiche eseguite:** per ogni partita il codice di controllo calcolato nel browser coincide con quello ricalcolato dallo script sul file salvato (nessuna alterazione di trascrizione); una seconda lettura di Como-Cagliari a distanza di minuti ha dato lo stesso codice. Margini del bookmaker plausibili: 1X2 tra 5,9% e 7,3%, Under/Over tra 8,0% e 9,3%, Gol/No Gol tra 8,4% e 9,4%. Gli orari di tutte le 10 partite coincidono con `dati/calendario.json`.

**Anomalia registrata, non corretta:** Como-Cagliari, doppia chance 1X a 1,03 e X2 a 3,20, lontane dai valori impliciti dall'1X2 (circa 1,12 e 3,66). Il valore e' stato letto due volte in modo identico: e' il prezzo mostrato da Eurobet.

**Limiti:** una sola giornata, una sola lega; nessuna integrazione nel modello, nelle soglie o nel registro delle previsioni; termini d'uso di Eurobet non verificati; tabella dei nomi delle squadre non ancora scritta; la prima lettura di Parma-Roma ha avuto un caricamento incompleto ed e' stata scartata e rifatta.

**Decisioni aperte (di Domenico):** se usare Eurobet solo come prezzo di gioco, con la probabilita' ancorata al mercato piu' efficiente (proposta di Claude), o anche come riferimento del modello.

**Prossima attivita':** registro delle proposte (letture del modello, Eventi Combinati, Cluster) con prova temporale; sezione di affidabilita' nella dashboard.

## 2026-11-17T15:10:00+01:00 — Quote Eurobet tolte dal ramo pubblico

**Motivo (decisione di Domenico, "ok" alla proposta di Claude):** il commit `40c44f7` aveva pubblicato in un repository pubblico le quote di un bookmaker, senza aver verificato i termini d'uso. **Fatto:** file rimosso dal ramo principale (`git rm --cached`), cartella `dati/quote_eurobet/` aggiunta a `.gitignore`, copia durevole nel progetto privato Claude "SCOMMESSE". **Limite:** il file resta nella cronologia di git del repository pubblico (commit `40c44f7`); riscrivere la cronologia e' un'operazione distruttiva e non e' stata eseguita. Va deciso se farlo.


## 2026-11-17T16:30:00+01:00 — Registro delle proposte (Eventi Combinati e Cluster) con prova temporale

**Fatto (verificato con test):** `assets/js/combo.js` separato in calcolo puro `calcola(DATA_PRO, adesso)` + grafica; l'HTML dei riquadri e' identico al precedente su 4 date (19, 21, 23, 25/11, 3 anche con i dati nuovi). Nessuna regola, soglia o selezione cambiata. `scripts/proposte_cli.js` esegue la stessa funzione in Node; `scripts/registro_proposte.py` registra in `dati/proposte_live.csv` solo proposte con tutte le partite future e con orario con fuso; la prima registrazione non si riscrive; la stessa proposta non si duplica anche se cambiano le quote; valutazione a risultato noto (V/P). `aggiorna_dashboard.py` aggiunge `inizioUtc` e `chiave` alle partite e aggiorna il registro (non in `--anteprima`); `DATA_TRACK.proposte` contiene il riepilogo. Test: `tests/test_proposte.py` (9 OK), `tests/test_integrita.py` (30 OK).

**Limiti:** il registro non e' ancora stato scritto con dati reali (l'aggiornamento non e' ancora stato eseguito dopo la modifica); il workflow richiede Node (presente su ubuntu-latest, non verificato su questo workflow); le proposte con quote "equa" (senza quote Bet365) sono registrate col tipo indicato e andranno valutate separatamente da quelle a quota reale; combo interne alla partita non incluse.

**Prossima attivita':** sezione grafica di affidabilita' con barra di avanzamento settimanale (calibrazione per fascia, "dati insufficienti" finche' il campione e' piccolo).

## 2026-11-17T15:40:00+01:00 — Limiti del registro proposte ridotti

**Fatto:** il workflow ora installa Node 20 in modo esplicito (`actions/setup-node@v4`) e ha un passo che segnala con avviso se il registro proposte non risulta aggiornato; il riepilogo (`DATA_TRACK.proposte`) separa le proposte per categoria di quota (`quota:reale`, `quota:derivata`, `quota:equa`) oltre che per tipo. Test: 40 OK (1 nuovo); YAML del workflow valido (sintassi, non esecuzione).
**Non verificato:** l'esecuzione reale del workflow con Node e la scrittura di `dati/proposte_live.csv` (serve il prossimo aggiornamento o un avvio manuale).

## 2026-11-17T15:30:00+01:00 — Prova reale del registro proposte (workflow #24, avvio manuale richiesto da Domenico)

**Verificato:** workflow #24 completato con successo (1m 9s); Node funziona nel workflow; il log riporta "Proposte: 6 nuove registrate, 0 scartate"; `dati/proposte_live.csv` ha 6 righe (3 Eventi Combinati, 2 Cluster a coppia, 1 Cluster singola) su Serie A, Premier, LaLiga, Bundesliga, tutte con orario UTC futuro (21/11) e stato "aperta". **Limite:** tutte e 6 con quota "equa" (le partite non hanno ancora quote di mercato); la regola "prima registrazione immutabile" fa si' che queste proposte restino "equa" anche quando arriveranno le quote reali. Le proposte a quota reale saranno una seconda serie, con altra composizione. **Aperto:** decidere se tenere questa regola (consigliato per l'onesta' della prova temporale).

## 2026-11-17T16:00:00+01:00 — Sezione grafica "Affidabilità delle proposte"

**Fatto (verificato in Chrome headless):** nuovo pannello nella pagina (marcatore `/*PROPPANEL*/`, generato da `aggiorna_dashboard.py`): barra di avanzamento verso la prossima tappa (30, 100, 400, 1600 proposte valutate), colonne per settimana (registrate/valutate), tabella per gruppo e per categoria di quota, tabella per fascia di probabilità (previsto contro reale). Sotto 30 casi mostra "dati insufficienti" invece delle percentuali. Il confronto per fascia e il Brier fanno si' che le quote alte non pesino sull'affidabilita' come le quote basse. Render controllato con dati fittizi (solo per vedere la grafica, non salvati) e con i dati reali (0 valutate, nessun errore di pagina). Test: 41 OK.
**Limiti:** soglia di 30 casi e tappe 30/100/400/1600 sono mie scelte indicative, non statistiche del progetto; nessuna valutazione reale possibile prima del 22/11; la resa a quota Eurobet e l'indicatore di valore non sono ancora mostrati.
**Prossima attivita':** etichette di provenienza quote piu' visibili, badge di freschezza dati, segno per le partite senza quote.

## 2026-11-17T16:20:00+01:00 — Aggiunte grafiche: freschezza dati e provenienza quote

**Fatto:** (1) barra in alto con tre chip colorati: eta' della pagina (verde fino a 10 h, giallo fino a 24 h, rosso oltre), eta' degli ultimi risultati (verde fino a 4 giorni, giallo fino a 8, rosso oltre), incontri con quote di mercato (es. 0/186, rosso); soglie indicative scelte da Claude. (2) Su ogni scheda della striscia partite: "Quote reali" (verde) o "Senza quote" (ambra). (3) Nell'intestazione della partita: pillola con la fonte delle quote oppure "Senza quote di mercato: probabilita' solo dal modello (Brier 0.5764 contro 0.5337 del mercato)", con i valori letti dai dati. Test JS e Python OK (41 Python, test interfaccia con freschezza e presenza delle etichette).
**Verifica visiva:** chip su mobile controllati in Chrome headless (390 px). Striscia partite e intestazione NON verificate visivamente nel sandbox (manca lo stile caricato da internet): da controllare sul sito pubblicato.
**Nota di fatto:** oggi 0 incontri su 186 hanno quote di mercato e gli ultimi risultati sono dell'8/11 (9 giorni): i chip rossi dicono la verita' sullo stato dei dati.

## 2026-11-17T16:00:00+01:00 — Segnalazione di Domenico: "quota" 2.02 su Como-Cagliari contro 2.50 su Eurobet

**Verificato:** nella pagina, Como-Cagliari, lettura "Under 2,5" mostra 2.02 = 1/probabilita' del modello (49%), non una quota; la griglia delle quattro letture la chiamava "Quota:" senza dirlo (difetto di etichetta, corretto: ora "Quota equa (modello)" in ambra; "Quota rilevata" in verde solo se esiste una quota). Dalla lettura Eurobet del 17/11 13:44Z: 1 = 1.30, X = 5.60, 2 = 9.00, Under 2.5 = 2.50, Over 2.5 = 1.47. Il modello senza quote (nessuna partita ne ha oggi) da' 1 = 57%, X = 25%, 2 = 18%, contro il mercato (senza margine) circa 73%, 17%, 10%: scostamento forte su questa partita. **Non verificato:** "1 oppure Over 2,5" a 1.12 su Eurobet (le combo interne alla partita non sono state lette). **Causa strutturale:** mancano le quote di mercato nei dati (0/186) e la lettura Eurobet non e' collegata al sistema (decisione sul ruolo di Eurobet ancora di Domenico; termini d'uso non verificati).

## 2026-11-17T16:35:00+01:00 — Standardizzazione del processo di lettura Eurobet (prima dell'avvio)

**Fatto (nessuna quota letta in questo passo):** `docs/PROCEDURA_QUOTE_EUROBET.md` riscritta (v2: regola "da 3 giorni prima", quattro famiglie di mercati, passaggio a un altro operatore, regole di prudenza e di costo); `scripts/prossime_letture.py` (calendario delle letture dai dati della pagina; il 17/11 segna DA LEGGERE ORA Bundesliga 10, Ligue 1 11, LaLiga 13); `scripts/salva_quote_eurobet.py` con `--extra` per combo e Chance Mix (file `_extra`); `docs/consumo_letture.csv` (vuoto, con intestazione). Test: `tests/test_letture.py` (9) + 41 esistenti = 50 OK.
**Non fatto / non verificato:** estrattore del browser non salvato in `scripts/` (da scrivere e validare alla prima lettura contro le righe di Como-Cagliari del 17/11); nomi esatti delle schede combo e Chance Mix su Eurobet; costo reale di una lettura (da misurare con un pilota di una partita).
**Osservazione:** per l'Europa League il calendario della pagina indica "giornata 1" con 18 partite il 26/11: etichetta da controllare (non toccata).

## 2026-11-17 — Lettura Eurobet Serie A giornata 12 (combo + Chance Mix)
**Fatto:** lette e salvate (non nel repo pubblico) tutte e 10 le partite: 78 righe ciascuna (54 combo + 24 Chance Mix), controllo hash superato; Juventus-Venezia riletta dopo la contaminazione. Estrattore `scripts/estrattore_eurobet.js` validato in browser, in due fasi. Guardia anti-contaminazione in `salva_quote_eurobet.py`. Procedura aggiornata con le lezioni; consumo annotato in `docs/consumo_letture.csv` (stime, non token misurati).
**Non fatto / non verificato:** Bundesliga 10, Ligue 1 11, LaLiga 13, Premier 11 (principali, Multigol, combo, Chance Mix) non letti; coppe non ancora aperte; nessun collegamento delle quote al modello (decisione dell'utente); nessuna modifica a modello/soglie.

## 2026-11-17 — Quote Eurobet Serie A 12 sul sito (solo prezzo di gioco)
**Decisione dell'utente:** opzione 1 (prima aveva scelto un misto con l'ancora del modello, poi ci ha ripensato). **Fatto (locale, NON ancora pubblicato):** `scripts/quote_eurobet_lettura.py` estrae da `dati/quote_eurobet/*_gNN.txt` i soli mercati usati dalla pagina (1X2, Over/Under 2,5, Gol/No Gol, doppia chance) in `dati/quote_eurobet_pubbliche.json` (10 partite); `aggiorna_dashboard.py` le mostra come "Quota rilevata Eurobet" nei livelli di pronostico e nella spiegazione della scheda, quando football-data/Bet365 non quotano la partita. Verificato: probabilita', xG e quote eque identiche a prima, `proposte_live.csv` invariato, 52 test Python + test interfaccia OK.
**Non fatto / non verificato:** nessun cambiamento a modello, soglie, selezione delle proposte o `quoteMercato`; multigol, combo e Chance Mix NON pubblicati e non mostrati; il badge "Senza quote" resta (indica che il modello non ha l'ancora); termini d'uso Eurobet non verificati; pubblicazione in attesa di conferma.

## 2026-11-17 — Termini d'uso Eurobet: verifica (esito negativo per la pubblicazione)
Letta la pagina "Termini e condizioni" di Eurobet (eurobet.it/guida/index.html). Contiene un divieto esplicito di estrarre e/o riutilizzare, in tutto o in parte, contenuti, informazioni e materiali del sito senza consenso scritto di Eurobet, e cita data mining, robot, framing o strumenti simili. Conseguenze: (1) le quote Eurobet NON vanno pubblicate sul sito/repo pubblico: `dati/quote_eurobet_pubbliche.json` messo in `.gitignore` e tolto dal commit locale (nulla era stato pubblicato); (2) anche la lettura automatica con script nel browser e' problematica secondo quella clausola: da decidere con l'utente se sospenderla finche' non c'e' consenso scritto o una fonte di quote con licenza. Non e' un parere legale.

## 2026-11-17 — Inventario diritti e delimitazione del collaudo
Creato `docs/INVENTARIO_DIRITTI_FONTI.md`: Eurobet vietato; football-data.org richiede dicitura di attribuzione; The Odds API consente la visualizzazione in siti anche commerciali (piano gratuito non chiarito); API-Football non leggibile oggi; football-data.co.uk e api-ninjas non riletti (da config). Verificato che GitHub Pages e' pubblico per impostazione predefinita: l'accesso ristretto richiede Enterprise Cloud. Non verificata la visibilita' attuale del repo (API bloccata dal proxy). Nessuna modifica a modello, soglie o selezione.

## 2026-11-17 — Decisione collaudo
Domenico sceglie l'opzione A (link riservato, 4 persone). Pubblicati i commit `b4674a7` e `7f98a41` (codice e inventario, nessun dato Eurobet). Aperte: riscrittura cronologia git (`40c44f7` con quote Eurobet), fonte di quote con licenza (The Odds API: da chiedere se il piano gratuito consente la visualizzazione), quota inserita a mano (non ancora richiesta).

## 2026-11-17 — Pulizia fonte bookmaker
Per decisione di Domenico ("dobbiamo essere puliti") sono stati eliminati: dati salvati, estrattore, script di salvataggio e di lettura, calendario letture, procedura, registro consumi, test collegati e il codice del sito che mostrava quelle quote. Cronologia git riscritta per togliere gli stessi file da tutti i commit; la mail a GitHub Support per eliminare il vecchio commit e le viste in cache è stata preparata ma NON ancora inviata da Domenico. Non modificati (serve decisione di Domenico): etichette storiche di fonte nel modello, nello storico pronostici e nelle descrizioni delle skill.

## 2026-11-17 — Pulizia etichette e file con riferimenti al bookmaker
Ok di Domenico ("togliamo quello che ci rende sporchi"). Cancellati i file sintetici obsoleti non usati dal sito (`dashboard_database.js`, `scripts/dataset_dashboard_snippet.js`, `scripts/database_serie_a_completo.json`, cartella `scripts/_obsoleti_sintetici/`). Nella fixture `evals/verifica-giornata/files/storico-pronostici.csv` le 9 quote sono state sostituite con la quota equa (100/probabilita') e il tipo con `indicativa`. Default di `tipo_quota` e `fonte_chiusura` ora `Bookmaker`; testi di skill, guide e commenti resi neutri. Verificato: 41 test Python e test interfaccia ok, sintassi degli script modificati ok. Non verificato: la fixture `evals/podio-con-quote/prompt.md` contiene ancora 3 righe di quote di prova la cui origine non e' documentata (rietichettate "di prova"); i commit precedenti restano nella cronologia con i vecchi testi. Il modello, le soglie e la selezione non sono cambiati.

## 2026-11-19 — Controllo assenze di giovedì (partite del 20-21/11)
Eseguito da Claude su richiesta di Domenico (lontano dal computer). **Registrate 4 partite, tutte Serie A giornata 12**: Como-Cagliari, Lazio-Lecce, Parma-Roma, Napoli-Torino, in `dati/assenze_manuali.json` (fonti: Sisal, Affaritaliani, Virgilio.it, DAZN, CalcioNews24, ItaNews24, letti il 19/11). Dove le fonti discordano il giocatore è "Questionable" con il motivo annotato. **Non registrate le altre 24 partite**: per Premier League ho trovato fonti in conflitto (es. Bournemouth e Leeds, tracker diversi danno stati diversi) o non datate; per LaLiga, Bundesliga e Ligue 1 solo pagine di stagioni passate o senza elenco delle assenze. Quelle partite restano con il banner "assenze non verificate". Modello e soglie invariati; 41 test e test interfaccia ok.

**Integrazione delle 17:50 (stesso giorno):** aggiunte 3 partite con fonti trovate in un secondo giro: Manchester City-Fulham, Troyes-Le Havre, Lille-Lione (quest'ultima da fonte unica). Totale registrate: 7 su 28. Restano senza record: 21 partite (Premier: Chelsea-Leeds, Villa-Sunderland, Bournemouth-Forest, Spurs-Ipswich, Newcastle-Arsenal, Coventry-Crystal Palace; LaLiga: 5; Bundesliga: 8; Ligue 1: Nice-PSG, Monaco-Auxerre, Lens-Tolosa, Strasburgo-Brest) perché le fonti trovate mancano, sono vecchie o si contraddicono, oppure coprono una sola delle due squadre (es. Athletic: 3 assenti da conferenza stampa del 19/11, ma nulla di recente sull'Espanyol).

## 2026-11-24 — Controllo assenze Champions League, 5ª giornata (24/11)
Su richiesta di Domenico ("con la champions puoi procedere"). Registrate in `dati/assenze_manuali.json` le **9 partite del 24/11** (Galatasaray-Aston Villa, Bodø/Glimt-LASK, Real Madrid-PSV, Man City-Napoli, Arsenal-Dortmund, Feyenoord-Porto, Slovan-Betis, Lipsia-Lens, Como-AEK). Fonte: schede squadre di Sports Mole del 22-24/11, una per squadra; due squadre per partita. Dove le schede discordano (Guirassy, Chukwuemeka, Sallai) il giocatore è "Questionable". **Non registrati** per scelta prudente: Zine e Zubkov dell'AEK, Morante del Betis (nome letto da un riassunto automatico, non verificato). **Non fatte le 9 partite del 25/11**: per Inter-Stoccarda, PSG-Roma e Lille-Bayern c'è una sola squadra con fonte recente; le altre non sono state cercate. Fonte unica (Sports Mole) per tutto: non incrociata con i club. Dashboard ricostruita, memoria coppe ripristinata, 41 test e test interfaccia ok. Modello e soglie invariati; le assenze restano solo informative.

## 2026-11-27 — Coppe concluse e prima giornata di campionato dopo la pausa
Su richiesta di Domenico ("controlla le coppe... stasera iniziano i campionati, fai tutto"). **Coppe:** CL 5ª giornata (18 partite, 24-25/11) ed Europa League 5ª giornata (18 partite, 26/11) risultano tutte FINISHED nei file `dati/coppe/*_live.json`. Confronto con le probabilità in `previsioni_*.csv` (Brier a 3 esiti): CL 0,585, esito più probabile azzeccato 12/18, log-loss 0,981; EL 0,653, 9/18, log-loss 1,073. **Non verificato:** le righe delle coppe non hanno il campo `registrata` (a differenza di `storico_live.csv`), quindi non posso provare che le probabilità siano state congelate prima delle partite; il campione è di 18 partite per coppa, troppo piccolo per concludere sulla qualità del modello. **Campionati:** i CSV di football-data risultano di nuovo aggiornati fino al 22-23/11 (si erano fermati all'08/11); `fixtures.csv` però contiene ancora solo partite del 24-26/11, quindi le quote di mercato per il nuovo turno non ci sono. **Assenze:** registrate 4 partite su circa 49 del turno 27-29/11: Werder Brema-Gladbach, Brest-Paris FC, Nottingham Forest-Chelsea (27/11), Amburgo-Bayern (28/11), da schede Sports Mole del 24-27/11 con entrambe le squadre. Arsenal-Man City, Everton-Liverpool e United-Brentford non registrate (una sola squadra con fonte recente o nessuna). Restano senza record circa 45 partite. Modello e soglie invariati, 41 test e test interfaccia ok.

## 2026-11-27 (pomeriggio) — Verifica di giornata dai CSV e altre assenze
Su richiesta di Domenico ("procedi con 1 e 2"). **Verifica:** creato `docs/VERIFICA_GIORNATA_2026-11-20_23.md` con le 48 partite del 20-23/11, risultati letti dai CSV football-data (non più dalle trascrizioni a mano) e probabilità da `storico_live.csv`, solo in lettura. Brier a 3 esiti modello 0,569 contro mercato 0,587 (differenza non significativa su 48 partite); esito più probabile azzeccato 29/48; Over 2,5 senza abilità dimostrata (Brier 0,248, previsto 58% contro 50% reale); proposte 7 vinte su 21 contro 32,6% atteso. Non verificato se le quote dei CSV siano di apertura o chiusura. `storico_live.csv` non toccato. **Assenze:** aggiunte Leeds-Coventry, Ipswich-Aston Villa (28/11) e Sunderland-Tottenham (29/11 secondo la scheda, 28/11 nel calendario) da schede Sports Mole del 26-27/11; totale 7 partite del turno 27-29/11 su circa 49. Restano da coprire Premier (Arsenal-City, Everton-Liverpool, United-Brentford, Fulham-Bournemouth, Brighton-Newcastle, Palace-Hull) e gli altri campionati. Modello e soglie invariati; 41 test e test interfaccia ok.

## 2026-11-28T09:30:00+01:00 — Controllo assenze del turno 28-30/11 (esecuzione programmata)
Eseguito da Claude (attività pianificata, nessuno collegato). Prima verifica: nei CSV football-data (I1, E0, SP1, D1, F1) non ci sono risultati del 24-27/11 (ultimi: 22-23/11). **Registrate 34 partite** in `dati/assenze_manuali.json` (Serie A 7, Premier 6, LaLiga 8, Bundesliga 5, Ligue 1 8); con le 7 già presenti sono 41 su 48 del turno. Fonte unica: schede Sports Mole del 26-28/11, entrambe le squadre per ogni partita; elenco con link in `docs/FONTI_ASSENZE_2026-11-28.md`. Raccolta fatta da 5 agenti per campionato; controllo a campione di 6 schede con una seconda lettura (Frosinone-Parma, Colonia-Elversberg, Paderborn-Schalke, Stoccarda-Francoforte, Lione-Monaco, Real Madrid-Alavés). Testi letti con uno strumento di estrazione, non confrontati con l'HTML originale né con i club.
**Non registrate (7):** Cagliari-Milan, Lecce-Atalanta, Espanyol-Getafe, Friburgo-Lipsia (scheda di questa stagione non trovata); Venezia-Bologna e Levante-Racing (schede del 25/11, e Sports Mole le colloca il 27/11); Paderborn-Schalke (la scheda parla di 7 infortunati dello Schalke ma ne nomina 3).
**Dubbi annotati:** Hull (scheda vaga, riepilogo Sports Mole diverso: giocatori "Questionable"); Hadjam e Boscagli (Brighton) discordanti; Fati e Salisu (Monaco) senza forfait esplicito per la gara; "Noava" (Alavés) con la grafia della pagina.
**Divergenze di calendario (non corrette):** per LaLiga openfootball indica 29/11 anche per partite che Sports Mole colloca il 28/11 (Elche-Atlético, Betis-Rayo, Real Madrid-Alavés, Málaga-Athletic) e il 30/11 (Espanyol-Getafe); Levante-Racing il 27/11 contro 29/11. Venezia-Bologna: 27/11 nel calendario manuale e su Sports Mole, 29/11 in openfootball. Risultati di queste due non verificati.
**Visibilità sul sito:** 27 dei 34 nuovi record compaiono. Le 6 di Premier no, perché la 12ª giornata non è nella pagina (data openfootball 28/11 senza orario: esclusa come non verificabile pre-partita), anche per le 5 che Sports Mole colloca il 29/11. Toulouse-Rennes non si abbina per il nome ("Rennes" contro "Stade Rennais FC 1901"); codice non modificato.
**Verifiche:** pagina ricostruita, memoria coppe ripristinata, `index.html` copiato; 41 test Python e `tests/test_interfaccia.js` superati; `storico_live.csv`, `proposte_live.csv`, modello, soglie, catalogo e previsioni coppe invariati. **Prossima attività:** ricontrollare le schede mancanti per le partite del 29-30/11.

## 2026-12-01T03:45:00+01:00 — Risultati del turno 27-30/11: confronto provvisorio (richiesta di Domenico)
Nei CSV football-data non ci sono ancora risultati oltre il 23/11 (ultimo scarico 30/11 08:29 UTC). Risultati delle 48 partite raccolti dal web da 5 agenti, **non salvati nel repository** (restano da riscontrare sui CSV; TheStatsAPI non utilizzabile: chiave revocata). Probabilità lette dalla pagina del commit `3eac9b7` (27/11 14:17 UTC, prima della prima partita), non da `storico_live.csv`, che per questo turno ha solo la Serie A ed Espanyol-Getafe. Esito più probabile azzeccato 25/48 (attesi 25,0); Brier a 3 esiti 0,628 (turno precedente 0,569); nessun confronto con il mercato. Over 2,5: previsto 59%, reale 34/48; Brier 0,219 contro 0,207 della frequenza costante. Proposte: 1 vinta su 8 (attese 2,2; gambe condivise, non indipendenti). Dubbi: Werder-Gladbach 3-3 su quattro pagine, 3-1 in un riassunto di Sportschau. Nessun file di registro, modello o soglia modificato. Voce inviata al remoto su richiesta del controllo di fine sessione (hook). **Prossima attività:** dopo lo scarico di giovedì 3/12, verifica dai CSV se Domenico la vuole.
