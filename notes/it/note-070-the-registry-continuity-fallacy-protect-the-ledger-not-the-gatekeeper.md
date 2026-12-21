---
title: "Nota 70: La fallacia della continuità del registro — proteggere il registro, non il custode"
author: "Lu Heng (卢恒)"
note: 70
language: it
published: 2026-06-24
source: https://heng.lu/it/the-registry-continuity-fallacy-protect-the-ledger-not-the-gatekeeper/
license: CC BY 4.0
credit: "Lu Heng (卢恒), heng.lu"
---

# Nota 70: La fallacia della continuità del registro — proteggere il registro, non il custode

Lu Heng (卢恒) — heng.lu — 2026-06-24

La Nota 69 ha posto una domanda semplice:

Stabilità di che cosa?

Sotto di essa se ne nasconde un’altra.

Continuità di che cosa?

I Regional Internet Registries presentano spesso la continuità del registro come argomento per preservare l’istituzione che attualmente gestisce il registro. Nella controversia su AFRINIC, questo diventa un ritornello noto:

AFRINIC va protetto perché l’Africa non può permettersi il crollo del proprio registro dei numeri.

La prima parte è discutibile.

La seconda è vera.

L’Africa non può permettersi di perdere la continuità della registrazione dei numeri. Nessuna regione può. L’unicità va preservata. Le registrazioni devono restare accurate. I servizi RDAP, WHOIS, DNS inverso e RPKI devono continuare. Le reti in funzione non devono essere destabilizzate. I clienti a valle non devono diventare danni collaterali. Le controversie sulle risorse devono avere una sede indipendente in cui essere decise.

Ma nulla di tutto ciò dimostra che vadano preservati anche l’attuale consiglio di amministrazione di AFRINIC, l’attuale interpretazione del suo Registration Service Agreement, l’attuale narrazione sull’uso fuori regione, l’attuale immagine istituzionale di sé o gli attuali poteri di controllo all’accesso.

Questa sostituzione è la fallacia della continuità del registro.

La continuità del registro, di per sé, non è una fallacia.

La fallacia è sostenere che la continuità della funzione richieda la continuità di ogni autorità rivendicata dall’istituzione che oggi la svolge.

Non la richiede.

La Nota 69 ha distinto la stabilità istituzionale dalla stabilità delle reti instradate e della continuità dei clienti. La Nota 70 porta la distinzione un livello più in profondità: la continuità dei servizi del registro va separata dalla continuità del potere della società che gestisce il registro.

La funzione è reale

La funzione di registro conta.

I numeri di Internet devono restare unici. A due operatori tra loro estranei non si può attribuire la stessa pretesa esclusiva di registrazione sullo stesso blocco di indirizzi. Le registrazioni storiche vanno conservate. I cambi di controllo vanno registrati. Le alterazioni fraudolente vanno impedite. I servizi pubblici di directory devono restare disponibili. Le attestazioni di sicurezza devono restare verificabili.

Questo non è teatro politico.

È coordinamento reale.

AFRINIC oggi fornisce o supporta dati di registrazione, RDAP, WHOIS, DNS inverso, RPKI e i relativi servizi di instradamento. Questi servizi hanno un valore operativo. La documentazione stessa di AFRINIC descrive RPKI, DNS inverso e registri di instradamento come servizi essenziali accanto alla gestione degli indirizzi IP e degli ASN.

L’errore comincia quando queste funzioni vengono impacchettate insieme a una categoria di pretese del tutto diversa:

Che AFRINIC rappresenti l’Africa.

Che la sua regione di servizio gli conferisca uno status politico.

Che il suo consiglio di amministrazione possa ampliare il significato del RSA dopo che le risorse sono diventate operativamente radicate.

Che possa regolare il leasing, l’uso commerciale o la geografia dei clienti.

Che contestarne la discrezionalità minacci Internet.

Che preservare i servizi tecnici richieda di proteggere l’istituzione dalla normale responsabilità giuridica.

Nessuna di queste proposizioni discende dalla necessità di mantenere un registro.

Un database ha bisogno di continuità.

Una pretesa di sovranità no.

Che cosa richiede davvero la continuità del registro

Il requisito di continuità si compone di cinque parti.

Unicità dei numeri

La stessa risorsa numerica non deve essere registrata contemporaneamente a favore di pretendenti incompatibili.

È la giustificazione tecnica originaria del livello del registro. È circoscritta. È oggettiva. È verificabile.

L’unicità non richiede che il registro decida se approva o meno il modello di business di un operatore. Non richiede una teoria della lealtà commerciale regionale. Non richiede che il registro possieda il valore creato attraverso l’uso del numero.

Richiede una risposta accurata a una domanda limitata:

Chi detiene attualmente la pretesa di registrazione riconosciuta su questa risorsa?

Accuratezza della registrazione

Il registro deve conservare informazioni accurate su risorse numeriche, titolari registrati, modifiche autorizzate, trasferimenti, stato di sicurezza e metadati pertinenti sulle controversie.

L’accuratezza richiede prove, tracce di audit e aggiornamenti controllati.

Non richiede un giudizio morale discrezionale.

Un registro può correggere un trasferimento falsificato.

Può impedire una registrazione duplicata.

Può registrare che una pretesa è contestata.

Non dovrebbe riscrivere la realtà operativa solo perché i suoi amministratori hanno adottato una nuova interpretazione politica di un vecchio contratto.

Il registro contabile (ledger) va protetto dalla corruzione.

Va protetto anche dall’istituzione che lo gestisce.

Continuità della pubblicazione e della sicurezza

RDAP, WHOIS, DNS inverso, repository RPKI e i relativi servizi di pubblicazione devono restare disponibili in caso di fallimento istituzionale, contenzioso, insolvenza, controversie di governance o transizione.

L’RPKI merita un’attenzione particolare. Non è un semplice file che si può copiare su un altro server. Certificati, repository, manifest, informazioni di revoca, ROA, assetti di firma e la fiducia delle relying party devono restare coerenti. La documentazione stessa di AFRINIC osserva che i validatori usano il Trust Anchor Locator di AFRINIC per recuperare gli oggetti dal suo repository RPKI.

Per questo una successione pianificata è necessaria.

Non per questo AFRINIC diventa immortale.

La complessità del passaggio di un servizio critico è un argomento per costruire un meccanismo di transizione prima del guasto. Non è un argomento per concedere un’autorità permanente all’operatore attuale.

Continuità delle reti in funzione e dei clienti

Le controversie sul registro non devono trasformarsi in interruzioni dell’instradamento, inquinamento della sicurezza, rinumerazioni forzate o disservizi per i clienti.

L’obbligo primario di continuità non è verso gli uffici del registro.

È verso le reti che usano i numeri.

Gli operatori hanno costruito infrastrutture attorno a queste risorse. I clienti hanno costruito sistemi attorno a quelle infrastrutture. Regole di sicurezza, allowlist, API, rapporti di pagamento, deployment cloud, contratti e sistemi di conformità possono dipendere tutti da identificativi di rete stabili.

Un’azione del registro che preserva l’autorità istituzionale minacciando quei sistemi non ha protetto la continuità.

L’ha capovolta.

Continuità di una giurisdizione indipendente

Le controversie ci saranno.

Le rivendicazioni di proprietà entreranno in conflitto. I trasferimenti saranno contestati. Si denunceranno frodi. I contratti saranno interpretati in modi diversi. Il controllo societario potrà cambiare. Creditori, tribunali, operatori e registri potranno essere in disaccordo.

La risposta non può essere lasciare che il registro agisca contemporaneamente da archivista, parte in causa, giudice e boia.

Un vero sistema di continuità ha bisogno di una sede indipendente in grado di decidere le controversie senza distruggere l’asset conteso.

Durante il giudizio, la regola predefinita dovrebbe essere la conservazione dell’ultimo stato operativo verificato. Il sistema può bloccare modifiche in conflitto. Non dovrebbe revocare, inquinare o ridistribuire risorse in funzione solo perché il registro ha preso una parte.

L’isolamento delle controversie fa parte della continuità.

L’autotutela del registro no.

Che cosa la continuità non richiede

Nessun pacchetto porta il nome di un amministratore di AFRINIC.

Nessuna risposta RDAP ha bisogno dell’orgoglio istituzionale di AFRINIC.

Nessuna delega di DNS inverso dipende da una narrazione politica sull’uso fuori regione.

Nessun ROA richiede la teoria secondo cui l’Africa sarebbe un’unica entità politico-amministrativa rappresentata da una società mauriziana.

Nessun invariante di unicità richiede un’interpretazione estensiva del RSA.

Ciò che deve continuare è:

Le registrazioni.

I servizi.

La catena di sicurezza.

La possibilità di effettuare aggiornamenti legittimi.

Il funzionamento delle reti esistenti.

La tutela dei clienti a valle.

La disponibilità di una giurisdizione indipendente.

Ciò che può essere sostituito comprende:

Il consiglio di amministrazione.

Il guscio societario.

L’operatore del servizio.

Il meccanismo delle policy.

La struttura delle tariffe.

Il quadro contrattuale.

La teoria dell’esecuzione.

Il monopolio rivendicato dall’istituzione sulla legittimità regionale.

Questa distinzione non è radicale.

È la logica di base di un’infrastruttura resiliente.

Più una funzione diventa critica, meno dovrebbe dipendere dalla sopravvivenza, dalla buona volontà o dalla teoria giuridica di una singola organizzazione.

Il sistema dei RIR lo ha già ammesso

Il lavoro sulla continuità svolto dallo stesso sistema dei RIR dimostra che le funzioni di registro possono essere separate dall’istituzione che oggi le svolge.

Nel 2020 una discussione dell’NRO su un backend di emergenza ha individuato WHOIS/RDAP, DNS inverso, RPKI e IRR come servizi che richiedono un backup. Ha preso in esame snapshot dell’ultimo stato valido noto e la possibilità che un altro RIR attivasse i servizi quando un RIR entra in stato di emergenza.

I principi proposti per l’ICP-2 hanno poi stabilito che un RIR dovrebbe mantenere ridondanze e partecipare a una condivisione delle registrazioni sufficiente a consentire a un altro RIR di svolgerne i servizi. Lo stesso documento prevedeva il trasferimento delle operazioni a un successore o a un’entità provvisoria dopo la revoca del riconoscimento.

Queste proposte restano troppo incentrate sul club dei RIR in carica. Presuppongono che la continuità debba essere controllata dalla stessa classe istituzionale la cui autorità è messa in discussione.

Ma ammettono il fatto essenziale.

Il guscio è sostituibile.

Il servizio può essere trasferito.

Le registrazioni possono essere condivise.

Un successore può svolgere la funzione.

Una volta ammesso questo, «AFRINIC deve sopravvivere perché il registro deve sopravvivere» non è più un’affermazione tecnica.

È una preferenza istituzionale.

Dalla continuità all’immunità

La fallacia della continuità del registro diventa pericolosa quando viene usata per ottenere uno scudo politico o giuridico.

La sequenza è prevedibile.

Prima l’istituzione dichiara che i suoi servizi sono indispensabili.

Poi tratta se stessa come indistinguibile da quei servizi.

Una sfida al consiglio di amministrazione diventa una sfida al registro.

Una sfida a un’interpretazione del RSA diventa una minaccia all’unicità.

Un’ordinanza del tribunale diventa una minaccia alla stabilità di Internet.

Una richiesta di portabilità diventa un attacco al sistema regionale.

Una domanda di giudizio indipendente diventa un’ingerenza nella governance della comunità.

Infine, proteggere la continuità diventa proteggere l’istituzione dalla responsabilità.

Questo è riciclaggio della continuità.

Un requisito tecnico reale viene usato per proteggere pretese di autorità che non c’entrano nulla.

L’istituzione tiene la funzione davanti a sé come uno scudo.

Il messaggio implicito è semplice:

Non poneteci limiti, perché da noi dipende qualcosa di importante.

Ma una dipendenza critica dovrebbe portare alla conclusione opposta.

Più la funzione di registro è importante, più il suo operatore deve diventare verificabile, replicato, portabile, separabile e sostituibile.

Un’infrastruttura indispensabile richiede amministratori sostituibili.

Tutto il resto è architettura dell’ostaggio.

Un’architettura della continuità

L’alternativa alla protezione dell’istituzione non è il crollo del registro.

È un’architettura della continuità esplicita.

Primo: lo stato autorevole del registro dovrebbe essere versionato, verificabile in modo indipendente e replicato di continuo fuori dal controllo esclusivo di un singolo soggetto societario. Una catena storica delle modifiche autorizzate deve sopravvivere a controversie nel consiglio di amministrazione, insolvenza, contenzioso e guasti tecnici.

Secondo: RDAP, WHOIS, DNS inverso e i relativi servizi di directory dovrebbero disporre di meccanismi di failover collaudati. I piani di continuità dovrebbero individuare i dati, le credenziali, le modifiche di delega e l’autorità operativa necessari per spostare ciascun servizio.

Terzo: la successione dell’RPKI va progettata come un processo di sicurezza di primo livello. Richiede regole definite per la custodia delle chiavi, continuità dei repository, procedure di pubblicazione d’emergenza e un percorso di migrazione credibile per certificati e autorizzazioni. Un backup statico non basta.

Quarto: l’amministrazione del registro va separata dall’esecuzione. L’operatore che tiene la registrazione non dovrebbe avere l’autorità unilaterale di distruggere la posizione operativa sottostante a causa di un disaccordo commerciale o politico.

Quinto: le controversie dovrebbero essere registrate senza contaminare operazioni estranee. Una risorsa contesa può portare metadati sul conflitto. I trasferimenti in conflitto possono essere sospesi. Le rotte esistenti e gli oggetti di sicurezza validi non dovrebbero essere distrutti, salvo che lo richieda espressamente una decisione indipendente.

Sesto: la portabilità deve diventare un diritto di continuità inderogabile. Un titolare di risorse dovrebbe poter spostare i servizi di registrazione presso un successore qualificato senza rinumerare la propria rete e senza dover ottenere un permesso discrezionale dall’istituzione che sta lasciando.

Settimo: i presupposti che fanno scattare la continuità devono essere oggettivi e trasparenti. Il failover non dovrebbe dipendere soltanto dal giudizio politico del consiglio di amministrazione di un altro RIR. Tribunali, custodi tecnici indipendenti, rappresentanti dei titolari di risorse e criteri operativi predefiniti possono avere tutti un ruolo.

L’obiettivo non è creare un altro sovrano al di sopra di AFRINIC.

L’obiettivo è fare in modo che non serva affatto alcun guardiano dai poteri sovrani.

AFRINIC può continuare

Separare AFRINIC dalla continuità del registro non richiede di distruggere AFRINIC.

AFRINIC può continuare a gestire servizi tecnici.

I suoi dipendenti possono preservare preziose conoscenze operative.

I suoi sistemi possono restare parte di un’architettura di transizione.

La sua esistenza societaria può proseguire, se è in grado di svolgere una funzione circoscritta, responsabile e sostituibile.

Ma queste possibilità non vanno confuse con un diritto a preservare ogni pretesa di autorità che AFRINIC abbia mai avanzato.

L’utilità tecnica non legittima l’eccesso istituzionale.

L’esperienza operativa non crea un titolo politico.

Continuare a gestire un registro non rende l’operatore proprietario della regione, delle risorse o del futuro.

AFRINIC può essere uno degli operatori delle funzioni di registrazione numerica africane.

Non può essere l’incarnazione metafisica della continuità di Internet in Africa.

La narrazione corretta del salvataggio

Esiste una versione razionale dell’affermazione secondo cui AFRINIC deve essere salvato.

È questa:

La continuità della registrazione dei numeri Internet per le reti africane deve essere protetta.

Significa proteggere l’unicità.

Proteggere registrazioni accurate.

Proteggere l’accesso a RDAP e WHOIS.

Proteggere il DNS inverso.

Proteggere la pubblicazione e la migrazione RPKI.

Proteggere le reti in esercizio.

Proteggere i clienti a valle.

Proteggere una risoluzione neutrale delle controversie.

Non significa:

Proteggere l’attuale consiglio di amministrazione da ogni contestazione.

Proteggere interpretazioni estensive dell’RSA.

Proteggere narrazioni politiche estranee alla regione.

Proteggere il prestigio istituzionale.

Proteggere un ruolo di guardiano a bassa responsabilità e ad alta discrezionalità.

Proteggere ogni pretesa di autorità solo perché avanzata dal registro in carica.

Sono obiettivi diversi.

Il fronte dei RIR ha bisogno di trattarli come uno solo.

Proteggere il registro contabile

La prova finale è semplice.

Quando qualcuno sostiene che AFRINIC debba essere protetto per garantire la continuità del registro, chiedete che cosa, esattamente, debba continuare.

Le registrazioni?

Conservatele.

I servizi di directory?

Replicateli.

Le zone inverse?

Predisponete il failover.

Il sistema RPKI?

Costruite un percorso di successione sicuro.

Le reti in esercizio?

Vietate le azioni unilaterali distruttive.

Le controversie?

Affidatele a un foro indipendente.

Ma se la risposta è che il consiglio di amministrazione di AFRINIC, la sua autorità sulle politiche, la sua narrazione territoriale e i suoi poteri discrezionali di enforcement debbano restare tutti al riparo da ogni contestazione, allora l’argomento non riguarda più la continuità.

Riguarda il controllo.

Proteggere il registro contabile, non il guardiano.

Proteggere la catena di custodia, non la catena di comando.

Proteggere la continuità delle reti africane, non la custodia del continente.

Il registro deve essere in grado di sopravvivere all’istituzione.

A Internet non si deve mai più sentir dire che preservare un database richiede di preservare una pretesa di sovranità privata.

La continuità del registro è necessaria.

L’immortalità istituzionale no.

Quale continuità sostenete?

Il sistema dei RIR dice di difendere la continuità.

Ma la continuità che difende con più coerenza non è quella della rete in esercizio.

È la continuità del proprio potere sull’infrastruttura in esercizio e sugli operatori di rete: il potere di approvare, sospendere, cancellare dal registro, reinterpretare e, in ultima istanza, far cessare le condizioni alle quali una rete può continuare a operare.

Questa non è continuità della rete.

È continuità del controllo.

La mia posizione è l’opposto.

Io proteggo la continuità della rete in esercizio: i suoi instradamenti, i suoi clienti, i suoi servizi, i suoi oggetti di sicurezza, l’affidamento contrattuale che vi si regge e la sua esistenza operativa.

Le istituzioni di registro possono continuare solo nella misura in cui servono questa continuità. Non acquisiscono un interesse superiore alla continuità per il solo fatto di detenere il database.

Quindi la domanda difficile non è rivolta ad AFRINIC, all’NRO o ai consigli di amministrazione dei RIR.

È rivolta a ogni operatore di rete:

Quale continuità sostenete?

La continuità della vostra rete in esercizio?

O la continuità del potere di un’istituzione di porre fine alla continuità della vostra rete?

Non esiste una risposta neutrale.

Se sostenete la prima, allora portabilità, giudizio indipendente, gestione non distruttiva delle controversie, separazione tra registro ed enforcement e failover a favore dell’operatore non sono riforme facoltative.

Sono l’architettura minima della continuità.

Se sostenete la seconda, allora dite chiaramente che cosa si sta proteggendo:

Non il registro.

Non Internet.

Non l’Africa.

Ma il potere permanente del guardiano sull’infrastruttura in esercizio.

Loro proteggono la continuità del potere sull’infrastruttura in esercizio e sugli operatori di rete.

Io proteggo la continuità della rete in esercizio.

Scegliete quale continuità viene prima.

Riferimenti

Nota 69: La fallacia della stabilità nell’argomento dei RIR

AFRINIC: Our Work

AFRINIC: Trust Anchor Locator

NRO EC Teleconference Minutes, 8 December 2020

ICP-2 Version 2 Principles Consultation Document

---

Lu Heng (卢恒) · Note 70 · https://heng.lu/it/the-registry-continuity-fallacy-protect-the-ledger-not-the-gatekeeper/ · CC BY 4.0

Lu Heng (卢恒) ha formulato la teoria dell’Internet decentralizzata, un punto di svolta nella storia di Internet.
