# CODEX ULTIMA — Roadmap di sviluppo aggiornata

**Aggiornata all'8 dicembre 2026**  
**Ultima release:** v1.2.0 (restyling V3)  
**Prossimo obiettivo:** v1.3.0 — Database Personali 2.0  
**Stato:** documento di pianificazione; versioni future e priorità sono proposte, non funzionalità già presenti.

## Identità e vincoli del progetto

CODEX ULTIMA è una suite gratuita, non commerciale e offline per la **preparazione del Game Master** di *Fabula Ultima*. Deve **affiancare Fultimator**, specialmente attraverso la compatibilità dei JSON, non sostituirne la gestione dei personaggi e dei combattimenti.

- La distribuzione rimane preferibilmente un **singolo file HTML offline**, anche se il codice di sviluppo potrà essere riorganizzato.
- Gli archivi personali non devono essere cancellati o sovrascritti senza consenso esplicito; preservare chiavi `localStorage` e compatibilità dei backup.
- Non modificare o reinserire contenuti eliminati dal database incorporato senza approvazione del proprietario.
- Tenere distinti contenuti ufficiali, community e personali, con provenienza e indicazioni sulle licenze.
- Mantenere l'iconografia verificata di Fabula Ultima nei riferimenti alle regole e una veste grafica originale e sobria (V3); non aggiungere skin multiple per ora.
- Nei changelog, riconoscere con trasparenza l'uso di **ChatGPT (OpenAI)** per le nuove versioni, senza presentare Gemini o Claude come collaboratori ancora attivi. Le attribuzioni storiche rimangono valide per le vecchie release.

## Avanzamento confermato

### v1.0.1 — Manutenzione iniziale
- [x] Backup e ripristino degli archivi personali.
- [x] Pulsanti Carica/Elimina affiancati e navigazione dei database personali più uniforme.

### v1.1.0 — Compatibilità PNG di Fultimator
- [x] Conservazione del JSON originale dei PNG importati per evitare perdite di campi non interpretati.
- [x] Schede dettagliate e editor JSON avanzato dei mostri personali.

### v1.1.1 — Migliorie e ampliamento preset
- [x] Modificatori Fultimator mostrati con nomi leggibili.
- [x] Personaggi Classici portati a **105**.

### v1.1.2 — Correzioni
- [x] Filtri dei manuali per Personaggi Classici coerenti con le Classi richieste.
- [x] Cinque creature di *Spelunca Ultima* riconosciute come community, non ufficiali.
- [x] Descrizioni autonome dei Pericoli 2d6 = 8 e 9 in Dungeon Casuale.

### v1.2.0 — Restyling V3
- [x] Interfaccia verde/avorio/rame; navigazione laterale desktop e menu mobile.
- [x] Icone Game-icons.net nei menu; nove simboli dei danni nei riferimenti del Bestiario, con crediti.
- [x] Restyling applicato alle dieci sezioni; numero di preset e database incorporati conservati.
- [x] Test automatici/isolati di navigazione, generazione, PNG e backup nella fase di rilascio.
- [x] Prima prova dell'autore: aperta v1.2.0, gli stessi mostri personali già importati risultano visibili.
- [ ] **Backup reale dei dati personali dell'autore** da esportare e conservare in una cartella separata; visibilità del database ≠ backup.
- [ ] Test facoltativo di ripristino su un ambiente separato (non sovrascrivere l'archivio operativo durante la prova).

## Prossimo sviluppo: v1.3.0 — Database Personali 2.0 (priorità massima)

**Perché adesso:** abbiamo numerosi JSON e homebrew della community; importazione uno alla volta, duplicati e modifica dei salvataggi sono ormai il principale collo di bottiglia. L'obiettivo è rendere gli archivi affidabili e comodi **senza toccare il database incorporato**.

### Fase A — Sicurezza e integrità dei dati (prima di tutto)
- [ ] Controllo degli errori di `localStorage` e messaggi di salvataggio veritieri (anche con spazio esaurito).
- [ ] Visualizzazione sicura dei testi importati: escape/sanificazione dei valori dinamici, specialmente dove si usa `innerHTML`.
- [ ] Validazione dei JSON: struttura, file troppo grandi, campi mancanti, tipi inattesi; nessuna modifica silenziosa dei contenuti.
- [ ] Rilevamento dei duplicati e anteprima delle operazioni prima della conferma.
- [ ] Test di regressione su un campione di backup preesistente, oltre a dati sintetici.

### Fase B — Gestione dei contenuti
- [ ] Operazioni distinte **Salva / Aggiorna / Salva copia / Elimina**, senza duplicazioni accidentali.
- [ ] ID stabili per i contenuti personali; scelta **salta / sostituisci / importa come copia**.
- [ ] Ricerca, ordinamento e filtri per nome, tipologia, manuale/fonte, autore, livello e tag.
- [ ] Possibili preferiti per ritrovare rapidamente i contenuti utilizzati spesso.

### Fase C — Importazione ed esportazione
- [ ] **Importazione multipla JSON/ZIP** per Ricompense Personali e Incantesimi Personali, preservando la compatibilità dei singoli file già preparati.
- [ ] Resoconto dettagliato: importati, duplicati saltati, incompatibili e motivi.
- [ ] Esportazione selettiva dei contenuti o di un archivio filtrato.
- [ ] Metadati facoltativi: autore, opera, pagina/URL, versione, ufficiale/community/personale, nota di bilanciamento.
- [ ] Backup versionato e, in futuro, ripristino/unione selettiva compatibili con le versioni precedenti.

**Prima implementazione concreta consigliata:** introdurre un flusso di importazione sicura con anteprima, gestione duplicati ed esito per la **scheda 3 (Ricompense Personalizzate)**; replicare sulla scheda 4 (Incantesimi Personali) soltanto dopo i test. Poi unificare le operazioni di modifica e ricerca. Nessun refactoring totale prima della prima verifica.

## v1.4.0 — Homebrew e community
- [ ] Archivio di **Qualità personalizzate** (7 già catalogate ma ancora non importabili come Qualità autonome).
- [ ] Archivio di **Sorgenti dell'Invocatore** (incluse quelle raccolte dal Compendio di Max).
- [ ] Importatori coerenti per Arcana, Magisemi e opzioni particolari supportate dal CODEX.
- [ ] Controlli regolistici *non invasivi*; distinguere testo originale, traduzione e adattamento.
- [ ] Pacchetti community con manifesto di fonte, autore, versione e dipendenze.

## v1.5.0 — Bestiario e Incontri 2.0
- [ ] Editor visuale completo dei PNG: statistiche, affinità, equipaggiamento, attacchi, incantesimi, azioni, note.
- [ ] Andata/ritorno Fultimator senza perdita dei campi originali, anche non compresi dall'interfaccia.
- [ ] Generatore e compositore di incontri più flessibili, con note sulla difficoltà.
- [ ] Boss con più fasi, gimmick, rinforzi e Orologi collegati.
- [ ] Schede compatte e pacchetti di incontri esportabili (separando dati CODEX da dati Fultimator).

## v1.6.0 — Preparazione sessioni e campagne
- [ ] Campagne/progetti separati per non mescolare contenuti di avventure diverse.
- [ ] Scheda «Prepara la sessione»: scene, luoghi, PNG, incontri, indizi, ricompense e note.
- [ ] Orologi ed eventi collegati; Villain Tracker potenziato.
- [ ] Collegamenti fra archivi (PNG, luogo, ricompensa, dungeon, spunto).
- [ ] Esportazione stampabile o Markdown della preparazione.

## v1.7.0 — Generatori più intelligenti
- [ ] Revisione del Generatore PG rispetto alle regole e alle opzioni dei manuali.
- [ ] Ricompense e bottino contestuali a livello, missione e limiti del gioco.
- [ ] Materiali/Forgiatura e Qualità coerenti con Natural Fantasy.
- [ ] Scoperte e Pericoli: controllo sistematico delle tabelle, inclusi rimandi non autonomi come «come sopra».
- [ ] Spunti, gimmick e dungeon guidati dal contesto narrativo, non solo casuali.

## v2.0.0 — Eventuale revisione tecnica
Solo se necessaria: codice sorgente più modulare e testabile, schema dati versionato, IndexedDB con migrazione dal vecchio `localStorage`, suite test automatizzata più ampia. Il risultato distribuito potrà comunque restare un HTML offline.

## Fuori ambito salvo nuove decisioni
- Ricreare l'intero simulatore di combattimento o il character builder di Fultimator.
- Ripristinare Classi/Abilità Eroiche eliminate volontariamente.
- Modificare tacitamente regole o schede homebrew.
- Integrare in massa illustrazioni di terzi senza averne verificato la licenza.
- Richiedere servizi online per funzioni fondamentali.

## Checklist obbligatoria di ogni release
- [ ] Copia HTML precedente conservata.
- [ ] Backup dei dati personali esportato e verificato prima di migrazioni/importazioni massive.
- [ ] Dati incorporati non modificati, salvo richiesta esplicita.
- [ ] Test su tutte e dieci le sezioni, inclusi browser mobile e file locale.
- [ ] Import/export Fultimator e operazioni di backup senza regressioni.
- [ ] Test di JSON validi, errati, duplicati e testi speciali.
- [ ] Changelog Markdown con novità, limiti, verifiche e credito IA appropriato.
- [ ] Prova dell'autore prima dell'etichetta «stabile».

---

**Nota sulle versioni:** la roadmap storica assegnava inizialmente la v1.2.0 ai Database Personali. Il restyling è poi diventato effettivamente **v1.2.0**; per non cambiare retroattivamente le release, il lavoro sugli archivi passa a **v1.3.0**, e gli interventi successivi slittano di conseguenza.