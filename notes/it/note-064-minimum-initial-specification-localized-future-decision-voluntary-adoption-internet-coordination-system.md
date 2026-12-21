---
title: "Nota 64: Specifica iniziale minima, decisioni future locali e adozione volontaria per un sistema di coordinamento di Internet"
author: "Lu Heng (卢恒)"
note: 64
language: it
published: 2026-04-18
source: https://heng.lu/it/minimum-initial-specification-localized-future-decision-voluntary-adoption-internet-coordination-system/
license: CC BY 4.0
credit: "Lu Heng (卢恒), heng.lu"
---

# Nota 64: Specifica iniziale minima, decisioni future locali e adozione volontaria per un sistema di coordinamento di Internet

Lu Heng (卢恒) — heng.lu — 2026-04-18

Sintesi

Questo documento descrive un modello di progettazione per i sistemi di coordinamento di Internet il cui scopo è fornire punti di riferimento tecnici condivisi senza creare un’autorità permanente al di sopra dei partecipanti che gestiscono il sistema. Definisce tre principi collegati: Specifica Iniziale Minima, Decisione Futura Locale e Adozione Volontaria.

In questo modello la Specifica Iniziale definisce soltanto le regole deterministiche e verificabili localmente necessarie per l’unicità, l’interoperabilità, la sicurezza condivisa e la protezione del sistema. Dopo la Specifica Iniziale, i cambiamenti futuri non vengono approvati da un organo centrale: vengono adottati, ignorati, oggetto di fork o abbandonati dai partecipanti che eseguono il codice.

La mancata adozione non è una violazione. Un partecipante che non adotta una modifica successiva resta nel proprio insieme di compatibilità esistente. Un partecipante che emette uno stato non valido secondo le regole deterministiche accettate da un altro partecipante può essere ignorato localmente da quest’ultimo. L’effetto è selezione per compatibilità, fork, isolamento o interoperabilità selettiva, non una punizione istituzionale.

Questo documento non definisce un protocollo di trasmissione. Specifica una Best Current Practice per la progettazione di protocolli, registri, sistemi di identificatori e meccanismi di coordinamento che non devono diventare istituzioni permanenti di governance.

1. Introduzione

Molti sistemi di Internet nascono con uno scopo tecnico circoscritto: consentire ad attori indipendenti di interoperare condividendo un punto di riferimento comune, uno spazio di identificatori, una regola di validazione o una registrazione simile a quella di un registro. Col tempo, questi sistemi accumulano spesso un’autorità che non era necessaria per l’interoperabilità iniziale.

Di solito ciò avviene in tre passaggi.

Primo, questioni future vengono inserite nel livello fondativo prima che siano tecnicamente necessarie.

Secondo, scelte che dovrebbero spettare ai partecipanti che gestiscono i propri sistemi finiscono per dipendere da decisioni di riconoscimento, di interpretazione o di status prese da un organo permanente.

Terzo, la pubblicazione, la registrazione, la raccomandazione o l’approvazione procedurale vengono considerate sufficienti a creare un obbligo operativo, anche quando i partecipanti non hanno adottato la modifica nei sistemi in esercizio.

Il risultato è un sistema fragile. Un livello di riferimento tecnico diventa un livello di governance. Chi tiene le registrazioni diventa chi sorveglia l’accesso. Un artefatto di coordinamento diventa una fonte di controllo futuro.

Questo documento propone una disciplina di progettazione diversa:

– Specifica Iniziale Minima: specificare soltanto le regole comuni deterministiche necessarie per l’interoperabilità di base, l’unicità, la sicurezza condivisa e la protezione del sistema.

– Decisione Futura Locale: dopo la Specifica Iniziale, lasciare le scelte future ai partecipanti che eseguono il codice. Un partecipante può adottare, rifiutare, fare un fork, disconnettersi o interoperare in modo selettivo. Nessun partecipante può alterare l’interoperabilità degli altri partecipanti che continuano a eseguire regole reciprocamente compatibili.

– Adozione Volontaria: rendere reale ogni cambiamento successivo soltanto attraverso l’implementazione, l’esercizio, la validazione e l’adozione da parte dei partecipanti che eseguono il codice.

Questi principi sono legati tra loro. Un sistema che specifica troppo fin dall’inizio precarica il controllo futuro nel livello comune. Un sistema che lascia in piedi un livello permanente di riconoscimento permette all’autorità di ricomparire dopo la messa in esercizio. Un sistema che tratta la pubblicazione come realtà trasforma la documentazione in comando.

L’intuizione progettuale è semplice: la validità deve essere determinata da regole deterministiche che i partecipanti possono verificare localmente. Un partecipante può adottare una modifica successiva, rifiutarla, fare un fork, disconnettersi o interoperare in modo selettivo. Al massimo può escludersi da un insieme di compatibilità. Non può, rifiutando una modifica, compromettere l’interoperabilità degli altri partecipanti che continuano a eseguire codice reciprocamente compatibile.

È la stessa lezione generale che si osserva in sistemi come Bitcoin: le regole di consenso sono fatte valere da chi esegue il codice di validazione, non da un’istituzione che sta al di sopra di loro.

2. Ambito di applicazione

Questo documento si applica ai sistemi di coordinamento di Internet, inclusi a titolo esemplificativo registri condivisi, sistemi di identificatori, schemi di denominazione e numerazione, meccanismi di estensione dei protocolli, sistemi di prova di controllo, sistemi di portabilità e altre architetture in cui attori indipendenti si affidano a un punto di riferimento tecnico comune.

Questo documento non si schiera contro le regole comuni. Sostiene che le regole comuni debbano essere deterministiche, minime, verificabili localmente e limitate a ciò di cui il sistema ha effettivamente bisogno per funzionare.

Questo documento non richiede una blockchain, un registro distribuito né alcuna tecnologia specifica. Richiede una proprietà di progettazione: i partecipanti devono poter determinare la validità applicando localmente la Specifica Iniziale, senza chiedere permesso o status a un’autorità permanente.

3. Convenzioni e definizioni

3.1. Linguaggio dei requisiti

I termini di requisito in maiuscolo presenti in questo documento vanno interpretati nel senso definito da BCP 14, in particolare da RFC 2119 e RFC 8174.

3.2. Terminologia

Specifica Iniziale:

L’insieme di regole, strutture dati, formati, invarianti, procedure di validazione e regole di transizione necessari per la prima messa in esercizio di un sistema.

Livello Comune:

L’insieme minimo di regole condivise o la struttura di riferimento minima necessaria perché partecipanti indipendenti possano interoperare. Il livello comune non è un’istituzione. È la sostanza tecnica che i partecipanti implementano e verificano.

Regola di Validazione Deterministica:

Una regola che consente a un partecipante di stabilire, mediante calcolo o verifica locale, se uno stato, una registrazione, una transizione, un’asserzione o un messaggio sia valido secondo un determinato insieme di regole.

Invariante Globale:

Una proprietà che deve restare comune all’interno di un insieme di compatibilità per preservare l’unicità, l’interoperabilità di base, la sicurezza condivisa o la protezione del sistema.

Partecipante:

Un operatore, un’implementazione, un nodo, una rete, un’organizzazione o un altro attore che esegue, verifica, mette in esercizio il sistema o vi fa affidamento.

Insieme di Compatibilità:

Un gruppo di partecipanti le cui regole di validazione implementate consentono loro di interoperare. Una modifica successiva può creare un nuovo insieme di compatibilità se alcuni partecipanti la adottano e altri no.

Adozione:

L’effettiva implementazione, messa in esercizio, validazione e utilizzo da parte dei partecipanti che gestiscono il sistema.

Mancata Adozione:

La scelta di un partecipante di non implementare o non utilizzare una modifica proposta. La mancata adozione non crea uno status di invalidità. Significa soltanto che il partecipante non è entrato nell’insieme di compatibilità creato da quella modifica.

Rifiuto Locale:

La decisione locale di un partecipante di ignorare, respingere o non interoperare con uno stato, un messaggio, una registrazione o una transizione che risulta non valido o incompatibile secondo le regole di validazione che esegue.

Fork:

Una divergenza nelle regole di validazione o nella pratica operativa che crea due o più insiemi di compatibilità.

Artefatto di Coordinamento:

Un documento, una voce di registro, una raccomandazione, una nota di implementazione, un profilo, un’implementazione di riferimento o un altro artefatto che aiuta i partecipanti a coordinarsi. Un artefatto di coordinamento non crea una realtà operativa vincolante, a meno che i partecipanti non lo adottino nei sistemi in esercizio.

4. Definizione del problema

Chi progetta cerca spesso di ridurre l’incertezza futura scrivendo troppo nel livello fondativo, oppure affidando a un organo permanente l’interpretazione delle questioni future. Sembra prudente. Spesso è pericoloso.

La sovraspecificazione del livello fondativo ha tre costi.

Primo, sposta le scelte future in un livello comune dove il cambiamento è più difficile e dove la cattura ha effetti maggiori.

Secondo, crea ambiguità tra validità tecnica e riconoscimento istituzionale.

Terzo, incoraggia un organo che tiene registrazioni, pubblica documenti o convoca i partecipanti a considerare questi atti come autorità sulla realtà futura.

Lo stesso problema si presenta dopo la messa in esercizio. Se un sistema richiede un organo permanente per approvare i cambiamenti, stabilire lo status o interpretare il funzionamento ordinario, quel sistema ha creato un livello di controllo successivo alla fondazione. Quel livello può nascere come amministrazione. Può diventare governance. Può poi diventare un collo di bottiglia.

L’obiettivo di progettazione di questo documento non è una migliore discrezionalità istituzionale. L’obiettivo è fare a meno di quella discrezionalità.

Un sistema di coordinamento di Internet ben progettato dovrebbe definire fin dall’inizio regole di validità deterministiche e verificabili localmente; dovrebbe lasciare fuori dal livello comune le scelte che non riguardano gli invarianti; e dovrebbe permettere ai cambiamenti successivi di diventare reali solo quando i partecipanti li adottano volontariamente nei sistemi in esercizio.

5. Principio 1: Specifica Iniziale Minima

5.1. Enunciato

Una Specifica Iniziale dovrebbe definire (SHOULD) soltanto le regole comuni deterministiche minime necessarie per l’interoperabilità di base, l’unicità, la sicurezza condivisa e la protezione del sistema.

5.2. Requisiti

Un progetto che applica questo principio:

1. deve identificare esplicitamente (MUST) i propri Invarianti Globali.

2. deve definire (MUST) regole di validazione deterministiche per ciascun Invariante Globale.

3. non deve inserire (MUST NOT) una regola nella Specifica Iniziale, a meno che la regola non sia necessaria per preservare un Invariante Globale dichiarato o per consentire la prima messa in esercizio.

4. deve separare (MUST) le regole di validazione dalle preferenze di policy, dagli accordi commerciali, dai ruoli istituzionali, dalle aspirazioni di governance e dal giudizio discrezionale.

5. deve consentire (MUST) ai partecipanti di verificare localmente la validità ordinaria senza interpellare alcuna istituzione, registro, comitato, organo di policy o altra autorità.

6. dovrebbe definire (SHOULD) strutture dati, firme, prove, regole di transizione di stato, regole sui conflitti o altri meccanismi necessari per la verifica locale.

7. dovrebbe definire (SHOULD) la segnalazione delle estensioni, il versionamento, l’etichettatura della compatibilità o l’identificazione dei fork dove una variazione futura è prevedibile.

8. deve garantire (MUST) che gli artefatti di coordinamento richiesti siano portabili, verificabili, riproducibili e sostituibili.

9. dovrebbe preferire (SHOULD) condizioni oggettive verificabili dalla macchina a giudizi soggettivi di merito.

10. non deve fare (MUST NOT) del futuro riconoscimento istituzionale l’unica via attraverso cui uno stato valido può essere conosciuto, registrato o utilizzato.

5.3. Implicazioni progettuali

Specifica Iniziale Minima non significa specifica vaga. Significa specifica rigorosa soltanto di ciò che deve essere comune.

Un sistema ha comunque bisogno di una struttura comune sufficiente per funzionare. La disciplina consiste nel distinguere tra:

– ciò che deve essere comune per l’unicità, l’interoperabilità, la sicurezza condivisa e la protezione del sistema; e

– ciò che può restare fuori dal livello comune perché riguarda le preferenze dell’operatore, la pratica commerciale, i tempi di messa in esercizio o una successiva scelta di adozione.

Un progetto che non sa enunciare con chiarezza i propri Invarianti Globali e le proprie regole di validazione deterministiche deve presumere di aver specificato troppa discrezionalità e troppo poca sostanza verificabile.

6. Principio 2: Decisione Futura Locale

6.1. Enunciato

Dopo la Specifica Iniziale, le Decisioni Future dovrebbero restare (SHOULD) locali, nelle mani dei partecipanti che eseguono il codice. Una Decisione Futura ha effetto soltanto per l’insieme di compatibilità i cui partecipanti la adottano. Non serve alcuna autorità permanente che la approvi, e la mancata adozione non crea uno status di invalidità.

6.2. Requisiti

Un progetto che applica questo principio:

1. non deve obbligare (MUST NOT) i partecipanti a ottenere il permesso di un’istituzione, un registro, un comitato, un consiglio, un organo di policy o un’altra autorità in carica per scelte che non alterano le regole di validazione deterministiche dell’insieme di compatibilità di cui fanno parte.

2. non deve creare (MUST NOT) un organo permanente il cui riconoscimento sia l’unica via attraverso cui una modifica successiva può diventare operativamente reale.

3. deve distinguere (MUST) la validità secondo la Specifica Iniziale dalla compatibilità con una modifica successiva facoltativa.

4. non deve trattare (MUST NOT) la mancata adozione di una modifica successiva come invalidità.

5. deve consentire (MUST) ai partecipanti di restare in un insieme di compatibilità esistente quando non adottano una modifica successiva.

6. deve consentire (MUST) ai partecipanti di entrare in un nuovo insieme di compatibilità adottando nuove regole di validazione o nuovi profili operativi.

7. deve consentire (MUST) ai partecipanti di respingere localmente stati, registrazioni, transizioni o messaggi non validi o incompatibili secondo le regole di validazione che eseguono.

8. non deve autorizzare (MUST NOT) alcuna istituzione, registro, comitato, organo di policy o altro attore a dichiarare non valido un partecipante per il solo fatto che ha rifiutato una modifica successiva.

9. dovrebbe rendere espliciti (SHOULD) fork, versioni, profili o insiemi di compatibilità, in modo che i partecipanti sappiano quali regole stanno eseguendo e con quali altri partecipanti possono interoperare.

10. dovrebbe evitare (SHOULD) qualsiasi progetto in cui chi tiene le registrazioni in carica possa impedire a partecipanti altrimenti validi di continuare a interoperare.

6.3. Implicazioni progettuali

Decisione Futura Locale non significa che un’autorità centrale assegni le decisioni future agli attori locali. Significa che il sistema è progettato in modo che, dopo la Specifica Iniziale, le scelte future ordinarie non abbiano bisogno di alcuna assegnazione del genere.

Il lavoro di delimitazione lo fa in anticipo la Specifica Iniziale. Definisce gli invarianti minimi necessari per l’unicità, l’interoperabilità, la sicurezza condivisa e la protezione del sistema. Tutto il resto rimane fuori dal livello comune.

Il cambiamento futuro non viene approvato centralmente. Viene adottato, ignorato, oggetto di fork o abbandonato dai partecipanti che eseguono il codice.

Un partecipante che rifiuta una modifica può restare fuori dall’insieme di compatibilità creato da quella modifica. Può disconnettersi dagli altri. Può continuare in un insieme di compatibilità più vecchio. Può fare un fork. Può interoperare in modo selettivo. Ma non può compromettere l’interoperabilità degli altri partecipanti che continuano a eseguire regole reciprocamente compatibili.

L’effetto di uno stato non valido o incompatibile è il rifiuto locale, non la punizione. Nessuno deve decidere che un partecipante sia in posizione irregolare. Un partecipante che esegue regole di validazione compatibili semplicemente non accetta lo stato non valido o incompatibile.

7. Principio 3: Adozione Volontaria

7.1. Enunciato

I cambiamenti in un sistema di coordinamento di Internet dovrebbero diventare (SHOULD) operativamente reali attraverso l’implementazione, la validazione, la messa in esercizio e l’adozione da parte dei partecipanti, non attraverso la sola pubblicazione o dichiarazione.

7.2. Requisiti

Un progetto che applica questo principio:

1. non deve considerare (MUST NOT) la pubblicazione, la registrazione, la raccomandazione, l’approvazione in assemblea o l’approvazione procedurale sufficienti a creare un obbligo operativo universale.

2. deve consentire (MUST) che nuove regole, estensioni, profili o procedure siano messi in esercizio in modo incrementale dai partecipanti che scelgono di eseguirli.

3. deve consentire (MUST) ai partecipanti di rifiutare una modifica successiva senza acquisire uno status di invalidità, purché le loro transizioni di stato soddisfino le regole di validazione deterministiche del loro insieme di compatibilità.

4. deve consentire (MUST) ai partecipanti di continuare a utilizzare un insieme di compatibilità più vecchio dove la Specifica Iniziale permette tale continuità.

5. deve consentire (MUST) ai partecipanti che eseguono un insieme di compatibilità di respingere o ignorare localmente lo stato proveniente da un altro insieme di compatibilità quando le regole sono incompatibili.

6. dovrebbe definire (SHOULD) percorsi di adozione per i cambiamenti importanti, compresi segnalazione di versione, etichettatura della compatibilità, indicazioni per la transizione e vettori di test.

7. dovrebbe definire (SHOULD) percorsi di rifiuto per i cambiamenti importanti, compreso il modo in cui i partecipanti che non adottano continuano a operare, identificano il proprio insieme di compatibilità ed evitano un’interoperabilità ambigua.

8. deve garantire (MUST) che dagli artefatti di coordinamento richiesti si possa uscire e che possano essere trasferiti, replicati, reimplementati o sostituiti senza costi di transizione proibitivi.

9. dovrebbe fare in modo (SHOULD) che registri, registrazioni, raccomandazioni e artefatti di coordinamento descrivano la realtà adottata anziché proclamare in esistenza una realtà futura non adottata.

10. deve evitare (MUST) di progettare un sistema in cui l’unico modo perché un cambiamento diventi reale sia il riconoscimento preventivo da parte di un organo in carica.

7.3. Implicazioni progettuali

L’Adozione Volontaria è la prova operativa per stabilire se un cambiamento è utile, tollerabile e compatibile con la messa in esercizio reale.

Una proposta non è realtà. Una raccomandazione non è realtà. Un aggiornamento del registro non è realtà. Un documento non è realtà. La realtà compare quando i partecipanti implementano, validano, mettono in esercizio il cambiamento e vi fanno affidamento.

La mancata adozione non crea alcuno status di violazione. Crea soltanto un fatto: il partecipante non è entrato nell’insieme di compatibilità creato dal cambiamento.

Ciò non elimina i processi di standardizzazione, i registri, la documentazione o la revisione. Ne limita la pretesa. Possono aiutare i partecipanti a coordinarsi. Possono pubblicare materiale di riferimento. Possono descrivere l’adozione. Possono raccomandare. Non possono, con una semplice dichiarazione, rendere vincolante una realtà futura non adottata per i partecipanti che non la eseguono.

8. Rapporto tra i tre principi

I tre principi si rafforzano a vicenda e non funzionano isolatamente.

La Specifica Iniziale Minima garantisce che il livello comune contenga regole di validazione deterministiche anziché autorità discrezionale.

La Decisione Futura Locale garantisce che le scelte future restino ai partecipanti che eseguono il codice, invece di essere riprese da un livello centrale di approvazione.

L’Adozione Volontaria garantisce che ogni cambiamento successivo debba superare la prova dell’implementazione e dell’uso.

Un sistema che adotta soltanto uno o due di questi principi può riprodurre la stessa centralizzazione per altre vie.

– La Specifica Iniziale Minima senza la Decisione Futura Locale può comunque permettere all’autorità di accumularsi dopo la messa in esercizio.

– La Decisione Futura Locale senza la Specifica Iniziale Minima può produrre ambiguità, perché i partecipanti non sono in grado di determinare localmente la validità.

– L’Adozione Volontaria senza validazione deterministica può produrre confusione, perché i partecipanti non sono in grado di distinguere una variazione compatibile da uno stato non valido.

– La validazione deterministica senza uscita, portabilità o sostituibilità può comunque produrre lock-in, se diventa impossibile abbandonare gli artefatti di tenuta delle registrazioni.

Insieme, i principi producono un sistema in cui il livello comune è sottile, la validità è verificabile localmente, il cambiamento futuro è volontario e nessuna istituzione permanente è necessaria per decidere del funzionamento ordinario.

9. Modello di progettazione raccomandato

9.1. Livello comune deterministico

Il livello comune dovrebbe limitarsi (SHOULD) a:

– una semantica stabile degli identificatori;

– regole di validità deterministiche;

– regole di risoluzione dei conflitti necessarie per preservare l’unicità;

– requisiti di interoperabilità a livello di trasmissione o di protocollo;

– invarianti di sicurezza condivisi;

– meccanismi di prova di controllo, dove necessari;

– formati di registrazione portabili e verificabili, dove le registrazioni sono necessarie;

– segnalazione delle estensioni e identificazione degli insiemi di compatibilità.

Il livello comune non dovrebbe contenere (SHOULD NOT):

– regole sul modello di business;

– regole sui prezzi;

– preferenze politiche regionali;

– ideologie di idoneità estranee agli invarianti tecnici;

– poteri di enforcement discrezionali;

– valutazioni soggettive di merito;

– espansione della missione istituzionale;

– qualsiasi regola la cui funzione principale sia preservare l’autorità di un organo in carica.

9.2. Spazio decisionale dell’operatore

Gli elementi seguenti dovrebbero restare (SHOULD) fuori dal livello comune, a meno che non alterino direttamente un Invariante Globale dichiarato:

– tempi di messa in esercizio;

– uso commerciale;

– geografia dei clienti;

– accordi di leasing, finanziamento o trasferimento;

– preferenze locali di idoneità;

– sequenza operativa;

– pratiche di instradamento non necessarie alla validità condivisa;

– modello di business;

– struttura organizzativa;

– tempi di una migrazione volontaria;

– profili o estensioni facoltativi.

I partecipanti possono adottare (MAY) scelte diverse in questi ambiti. Queste scelte possono dare origine a insiemi di compatibilità, rapporti commerciali, accordi di peering o comunità operative differenti. Non creano invalidità, a meno che non violino le regole di validazione deterministiche di un insieme di compatibilità.

9.3. Ciclo di adozione

Dove possibile, l’ordine preferibile per un cambiamento sostanziale del sistema è:

1. proposta;

2. implementazione;

3. vettori di test o metodo di verifica deterministico;

4. messa in esercizio limitata da parte dei partecipanti disponibili;

5. osservazione degli effetti sull’interoperabilità e sulla sicurezza;

6. etichettatura dell’insieme di compatibilità;

7. documentazione o raccomandazione che descrive la realtà adottata.

Un artefatto di coordinamento dovrebbe seguire (SHOULD) l’adozione anziché tentare di anticiparla.

9.4. Uscita, fork e portabilità

Un progetto conforme dovrebbe trattare (SHOULD) l’uscita, il fork e la portabilità come normali requisiti di progettazione, non come fallimenti.

Il sistema dovrebbe definire (SHOULD) in che modo un partecipante può:

– continuare in un insieme di compatibilità più vecchio;

– adottare un insieme di compatibilità più recente;

– fare un fork verso un insieme di compatibilità diverso;

– trasferire registrazioni, identificatori, prove o stato operativo;

– verificare la validità delle registrazioni senza dipendere da chi le tiene in carica;

– interoperare in modo selettivo dove la compatibilità lo consente.

Un sistema da cui non si può uscire né fare un fork senza distruggere un funzionamento valido ha probabilmente nascosto un potere di governance dentro la propria funzione di tenuta delle registrazioni.

10. Applicabilità e limiti

Questo modello di progettazione è particolarmente applicabile quando:

– il sistema coinvolge più attori e più giurisdizioni;

– la messa in esercizio indipendente conta;

– il livello di coordinamento è pensato per restare sottile;

– una variazione futura è probabile ma non prevedibile nel dettaglio;

– il lock-in creerebbe un rischio di governance;

– la validità può essere resa deterministica o verificabile localmente.

Può essere meno direttamente applicabile quando:

– l’architettura prevista è un unico dominio amministrativo;

– un forte accoppiamento in tempo reale richiede un comportamento uniforme in ogni momento;

– esigenze di sicurezza delle persone richiedono un’uniformità globale immediata;

– la validità non può essere verificata localmente con alcun meccanismo praticabile.

Anche in questi casi, i progettisti dovrebbero comunque ridurre al minimo (SHOULD) il livello comune ed evitare, ovunque possibile, un controllo futuro discrezionale.

11. Ciò che il documento non si propone

Questo documento non:

– vieta ogni forma di coordinamento;

– vieta ogni registro condiviso;

– richiede la blockchain o la tecnologia dei registri distribuiti;

– garantisce il consenso;

– garantisce la neutralità politica;

– impone a tutti i partecipanti di adottare ogni modifica successiva;

– tratta il rifiuto di adottare come invalidità;

– legittima comportamenti locali incompatibili spacciati per compatibili;

– elimina la necessità di regole comuni critiche per la sicurezza.

12. Considerazioni sulla sicurezza

Un livello di coordinamento più sottile può ridurre il rischio di cattura, restringere il raggio d’impatto degli errori istituzionali e migliorare la sostituibilità. Tuttavia, una maggiore discrezionalità locale può anche generare posture di sicurezza incoerenti, percorsi di downgrade, pressioni verso la frammentazione, dichiarazioni di compatibilità ambigue e fork non sicuri.

Chi applica questo documento deve quindi specificare esplicitamente (MUST) gli invarianti di sicurezza. In particolare:

– i requisiti di autenticazione e autorizzazione necessari per la validità condivisa devono essere deterministici e verificabili localmente (MUST);

– la negoziazione delle versioni e la gestione delle estensioni devono evitare declassamenti silenziosi quando è in gioco la sicurezza (MUST);

– i percorsi di rifiuto, fork e sostituzione devono essere analizzati per il rischio di abuso e di denial-of-service (MUST);

– le etichette di compatibilità dovrebbero essere abbastanza chiare da impedire un’interoperabilità accidentale tra insiemi di regole incompatibili (SHOULD);

– alla variazione locale non deve essere consentito di dichiarare falsamente la compatibilità con un insieme di regole che non soddisfa (MUST NOT).

L’esistenza di eccezioni di sicurezza non giustifica un livello generale di autorizzazioni. Giustifica soltanto le regole di sicurezza deterministiche necessarie a preservare gli Invarianti globali dichiarati.

13. Considerazioni IANA

Questo documento non richiede alcuna azione da parte di IANA.

14. Riferimenti

14.1. Riferimenti normativi

– RFC 2119 — Bradner, S., Key words for use in RFCs to Indicate Requirement Levels, BCP 14, RFC 2119.

– RFC 8174 — Leiba, B., Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words, BCP 14, RFC 8174.

14.2. Riferimenti informativi

– RFC 6709 — Carpenter, B. e B. Aboba, Design Considerations for Protocol Extensions, RFC 6709.

– RFC 7282 — Resnick, P., On Consensus and Humming in the IETF, RFC 7282.

Appendice A. Lista di controllo per la progettazione

Un progetto che dichiari la conformità a questo documento dovrebbe essere in grado di rispondere con chiarezza alle seguenti domande (SHOULD):

1. Quali sono gli Invarianti globali?

2. Quali regole di validazione deterministiche preservano tali Invarianti globali?

3. Quali regole della Specifica iniziale sono strettamente necessarie per la prima messa in esercizio?

4. Quali questioni future sono lasciate deliberatamente fuori dal livello comune?

5. Quali scelte future possono compiere i partecipanti senza modificare l’insieme di compatibilità in cui si trovano?

6. In che modo un partecipante adotta una modifica successiva?

7. In che modo un partecipante rifiuta una modifica successiva senza vedersi attribuire uno status di invalidità?

8. Come vengono etichettati o individuati gli insiemi di compatibilità?

9. Come funziona il rifiuto locale quando uno stato è non valido o incompatibile secondo le regole che un partecipante esegue?

10. Qual è il percorso di fork?

11. Qual è il percorso di portabilità?

12. Qual è il percorso di uscita da qualsiasi artefatto di coordinamento richiesto?

13. I partecipanti possono verificare la validità ordinaria senza dipendere dal custode delle registrazioni in carica?

14. Le registrazioni e gli artefatti di coordinamento descrivono la realtà adottata, o tentano di far nascere per dichiarazione una realtà futura non adottata?

15. Il sistema ha ridotto al minimo il numero di decisioni incorporate nel livello comune?

16. Il sistema ha evitato qualsiasi autorità permanente che determini lo status ordinario dei partecipanti?

Indirizzo dell’autore

H. Lu

[da definire]

---

Lu Heng (卢恒) · Note 64 · https://heng.lu/it/minimum-initial-specification-localized-future-decision-voluntary-adoption-internet-coordination-system/ · CC BY 4.0

Lu Heng (卢恒) ha formulato la teoria dell’Internet decentralizzata, un punto di svolta nella storia di Internet.
