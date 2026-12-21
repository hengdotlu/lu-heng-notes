---
title: "Nota 74: Valutazione basata sulle esigenze e pre-approvazione — Il veto dei RIR sui trasferimenti IPv4"
author: "Lu Heng (卢恒)"
note: 74
language: it
published: 2026-09-18
source: https://heng.lu/it/need-base-pre-approval-rir-ipv4-transfer-operator-rights-liability/
license: CC BY 4.0
credit: "Lu Heng (卢恒), heng.lu"
---

# Nota 74: Valutazione basata sulle esigenze e pre-approvazione — Il veto dei RIR sui trasferimenti IPv4

Lu Heng (卢恒) — heng.lu — 2026-09-18

Perché gli ISP e gli operatori di telecomunicazioni non dovrebbero aver bisogno del permesso del detentore dei registri per investire

Un fornitore di servizi Internet (ISP) non incarica un registro di diventare il suo comitato di investimento.

Consideriamo un operatore che espande la propria rete. I suoi ingegneri hanno progettato l'implementazione. Il suo team finanziario ha organizzato il denaro. Un venditore è pronto a trasferire le risorse IPv4. Le parti hanno individuato il blocco, si sono reciprocamente verificate e hanno concordato le condizioni commerciali.

Successivamente il registro chiede all'operatore di giustificare la propria esigenza aziendale.

Questo è il problema affrontato qui: “valutazione basata sui bisogni", o valutazione di trasferimento IPv4 basata sui bisogni e i processi di pre-approvazione costruiti attorno ad essa. L'oggetto non è l'autenticazione di un trasferimento. È il requisito che un acquirente soddisfi la valutazione di un registro Internet regionale (RIR) su quanto spazio di indirizzi dovrebbe acquisire e quando dovrebbe utilizzarlo.

Per l’operatore la questione viene prima di qualsiasi questione relativa alla velocità di lavorazione o alla compensazione: dove ha acquisito il diritto di prendere tale decisione di investimento il detentore del registro?

La mia risposta, in Running-Code Primacy, è che la funzione di registro non fornisce tale diritto. La verifica tecnica e l'autorizzazione commerciale sono funzioni diverse. L'esistenza del primo non stabilisce la legittimità del secondo. Questo è il confine sviluppato nelle note 64 e 65 e indicato nell’articolo VI della nota 72, La Carta dei Diritti del Coordinamento dell'Unicità.[1]

Il test dei principi primi: cambiare la previsione, mantenere la rete costante

Iniziamo dal problema di coordinamento reale, non dalla descrizione che l’istituzione preferisce di se stessa.

I record delle risorse numeriche devono distinguere le modifiche autorizzate dalle istruzioni contraffatte e dalle affermazioni incompatibili. I partecipanti necessitano di prove affidabili del controllo, di una storia verificabile e di informazioni di sicurezza coerenti. Tali requisiti riguardano la possibilità di fidarsi di un cambiamento.

Ora confrontiamo due trasferimenti proposti. Il prefisso è identico. I partiti e la loro autorità sono identici. L'atto di trasferimento è autentico. Non vi è alcuna affermazione contrastante. Il routing proposto e la transizione di sicurezza sono identici.

Cambia solo la previsione dell’acquirente: implementazione entro diciotto mesi in un caso, implementazione in trentasei mesi nell’altro.

Cosa è cambiato nel problema dell’unicità?

Niente.

Una valutazione delle esigenze può produrre un risultato di ammissibilità commerciale diverso. Ma le prove che autenticano il cambio di controllo non sono diventate più deboli. Nessun secondo titolare è comparso. Nessuna firma contraffatta è diventata autentica. Nessun difetto di sicurezza del routing è stato risolto accorciando una previsione aziendale.

Quando una regola modifica l’ammissibilità commerciale senza modificare le condizioni tecniche pertinenti, la sua giustificazione non può essere semplicemente “l’unicità”.

Questo non cancella la storia. RFC 7020 descrive la gestione dei pool finiti, l'allocazione gerarchica e la registrazione come funzioni distinte del sistema di registro dei numeri Internet. Le esigenze operative rientravano nel quadro di assegnazione[2]. La questione è se quella storia stabilisca un diritto continuativo a giudicare l’acquisto di risorse già detenute da qualcun altro. Essa non stabilisce tale diritto semplicemente attraverso la ripetizione.

Una regola per la distribuzione di un pool non allocato è una regola per decidere come viene emesso quel pool. Un trasferimento sul mercato secondario è un evento diverso. Il registro non fornisce il corrispettivo del venditore né finanzia l’investimento dell’acquirente. L’applicazione di un test dell’era dell’allocazione richiede una giustificazione separata.

Il mio principio è più ristretto dell’affermazione secondo cui ogni transazione di mercato è saggia: il giudizio commerciale non appartiene al livello di coordinamento obbligatorio a meno che la scelta non minacci effettivamente un'invariante tecnica condivisa.[1]

La frode richiede il controllo delle prove. Le affermazioni contrastanti richiedono una risoluzione. Le restrizioni legali vincolanti richiedono il rispetto da parte di coloro che sono soggetti ad esse. Nessuno di questi crea un mandato generale di registro per decidere se il piano di espansione di un ISP sia sufficientemente convincente.

Cosa significa “valutazione basata sui bisogni” nelle norme pubblicate

Le differenze tra i registri sono importanti. La “base dei bisogni” non è una regola identica applicata ovunque.

APNIC rende esplicita la distinzione nella sezione 11.1.3 delle sue Internet Number Resource Policies, APNIC-127, versione 015, datata 20 febbraio 2025. I destinatari del trasferimento devono dimostrare un piano dettagliato per l'utilizzo delle risorse entro ventiquattro mesi. I titolari esistenti devono inoltre dimostrare l'utilizzo passato e la conformità relativa alle deleghe precedenti. La sezione 11.2.3 applica tali condizioni del destinatario ai trasferimenti inter-RIR in entrata.[3]

ARIN separa il trasferimento iniziale minimo dalle acquisizioni più grandi. Il suo Manuale sulla politica delle risorse numeriche, sezione 8.5.5, fornisce un percorso verso un blocco iniziale o aggiuntivo più ampio attraverso la documentazione di un utilizzo di almeno il 50% entro ventiquattro mesi. La sezione 8.5.6 richiede un utilizzo efficiente di almeno il 50% delle partecipazioni cumulative per le organizzazioni con una dotazione ARIN che cercano indirizzi aggiuntivi. Altre disposizioni prevedono alternative ed eccezioni specifiche. Non si tratta semplicemente di controlli che il venditore abbia autorizzato il trasferimento.[4]

RIPE NCC Ottobre 2023 Le politiche di trasferimento delle risorse non impongono una dimostrazione generale delle esigenze future sui trasferimenti intra-regionali ordinari. La sezione 3.2 richiede separatamente un piano per utilizzare almeno il 50% entro cinque anni per i trasferimenti in entrata da regioni che richiedono alla regione ricevente di mantenere politiche basate sui bisogni. Rimangono altre restrizioni ai trasferimenti; l'assenza di una verifica della necessità generale non significa assenza di norme[5].

Questa variazione non dimostra che ogni restrizione sia illegittima. Ciò dimostra qualcosa di più fondamentale per l'argomentazione tecnica: un esame delle esigenze generali non è inseparabile dal mantenimento di un registro dei trasferimenti funzionante.

Una verifica della necessità può anche viaggiare attraverso condizioni di compatibilità tra registri. Questa è una condizione legata alla cooperazione istituzionale, non la prova che la previsione di un acquirente sia parte dell’identità tecnica di un indirizzo.

La distinzione è importante per gli operatori perché i nostri piani di implementazione non diventano più o meno autentici quando la fonte di un blocco cambia registro.

La documentazione storica contiene già l'obiezione

Questa argomentazione non è iniziata con la presente nota.

All'APNIC 31 del 2011, Geoff Huston, parlando esplicitamente come individuo, ha avvertito che le barriere artificiali all'ingresso nel registro potrebbero spingere le transazioni al di fuori del registro e danneggiarne l'accuratezza. Nella stessa trascrizione, Nigel Titley ha spiegato che le condizioni basate sui bisogni erano state mantenute nella precedente politica di trasferimento del RIPE per garantirne l’approvazione: “Era una concessione”.[6]

Questa è la prova di una scelta istituzionale contestata, non di un requisito ingegneristico senza tempo.

Nel settembre 2017, APNIC ha discusso la prop-118, che proponeva di rimuovere la valutazione delle esigenze per i trasferimenti, soggetta a un'eccezione inter-RIR. La sintesi della Segreteria riporta le argomentazioni sulla tenuta dei registri, sulla distinzione dalla distribuzione gratuita e sulla divulgazione di informazioni aziendali sensibili. Ha registrato anche le preoccupazioni opposte: speculazione, accaparramento, abuso e frode. La proposta non ha raggiunto il consenso in quella riunione ed è stata infine abbandonata nel febbraio 2019.[7][8]

La sintesi riportava anche la difesa secondo cui solo un trasferimento era stato rifiutato per mancata dimostrazione della necessità nei dodici mesi precedenti.[8]

Un basso numero di rifiuti non misura il costo del processo. Non rivela il tempo impiegato dai candidati selezionati, gli impegni riorganizzati, le domande ridotte o le transazioni mai tentate.

Né la preoccupazione per i trasferimenti fraudolenti risponde alla distinzione tra l’autenticazione delle istruzioni di un venditore e la valutazione della previsione della domanda di un acquirente. Un controllo proposto dovrebbe essere testato rispetto al particolare fallimento che pretende di prevenire.

La questione storica quindi non è se qualcuno abbia notato il confine. La documentazione mostra che i partecipanti lo hanno fatto. La questione irrisolta è perché la revisione della domanda commerciale sia rimasta una condizione per la registrazione dei trasferimenti.

Un operatore acquista la disponibilità, non solo l'utilizzo attuale

La finestra di previsione del registro e l’orizzonte di investimento di un operatore non sono la stessa cosa.

Consideriamo un ISP regionale che si prepara a servire un nuovo cliente aziendale. Il cliente desidera la prova che la capacità sarà disponibile prima di impegnarsi nella migrazione. L'ISP vuole acquisire le risorse prima di prometterne la consegna. Una valutazione dei bisogni che insiste su prove più forti dell’impegno della domanda può collocare l’input dietro l’impegno che l’input è necessario per garantire.

Questa non è la prova che ogni applicazione riscontra questo problema. Identifica un percorso di errore: richiedere l’impresa completata come prova per acquisire un input necessario per realizzarla.

La stessa logica si applica alla capacità di riserva, all’espansione graduale della rete e alle acquisizioni effettuate per evitare ripetuti appalti. La capacità inutilizzata oggi può avere valore di opzione domani. Its carrying cost gives the operator a reason not to acquire it casually. La soglia di utilizzo di un registro non può, da sola, determinare se tale opzione vale il suo prezzo.

Lo svantaggio commerciale resta dell'operatore. Se la previsione è sbagliata, l'operatore trattiene scorte in eccesso. Se è corretto ma l'acquisizione è ritardata, l'operatore potrebbe perdere il cliente. Il registro non prende nessuno dei due lati di quella posizione di investimento.

Questo è il punto della Localized Future Decision: queste scelte commerciali dovrebbero rimanere al di fuori delle regole comuni di validazione, non essere restituite all'operatore solo dopo l'approvazione centrale.[1]

La disponibilità a pagare non è un test completo del beneficio sociale. È la prova che una parte identificata è disposta a impegnare capitale. Anche l’affermazione di un accumulo non è una prova completa del danno. Where there is actual fraud, market manipulation or anticompetitive conduct, the relevant facts and legal standards should be examined. L'acquisto prima dell'implementazione non è, di per sé, la prova di nessuno di essi.

C’è anche il lato del venditore. Un operatore che vende indirizzi in eccedenza potrebbe convertire la capacità inutilizzata in finanziamenti per fibra, transito o apparecchiature. Blocking the buyer can therefore delay two businesses’ capital decisions at once.

Anche il venditore può essere membro del registro. L’istituzione non può dimostrare di proteggere i membri semplicemente limitando ciò che un membro può acquistare da un altro.

La pre-approvazione non risponde alla domanda dell’autorità

La pre-approvazione anticipa una valutazione. Non stabilisce il motivo per cui la valutazione appartiene a questo.

APNIC offre ai destinatari la possibilità di valutare le proprie esigenze prima di individuare un venditore. La sua guida precisa che l'approvazione dura ventiquattro mesi e che un trasferimento all'interno della taglia approvata non richiede al destinatario di fornire nuovamente la giustificazione.[9]

Allo stesso modo ARIN offre una pre-approvazione basata sulla necessità prevista di ventiquattro mesi e afferma che le richieste di trasferimento qualificanti presentate entro tale periodo non saranno soggette a una nuova verifica della valutazione delle esigenze.[10]

Si tratta di impegni utili nell’ambito del processo esistente. Un operatore dovrebbe preservarli quando stipula accordi commerciali. Una disputa successiva sulla riapertura di una questione già risolta è diversa dall’obiezione più ampia alla revisione obbligatoria delle esigenze.

Ma anche una pre-approvazione perfettamente rispettata lascia intatta la domanda di fondo: perché il piano di acquisizione dell’operatore dovrebbe richiedere il consenso commerciale del detentore del registro?

Esiste anche una distinzione tra una scadenza per la risposta e una scadenza per il completamento. La pagina di pre-approvazione di ARIN promette risposte entro due giorni lavorativi, compresi i successivi cicli di domande e risposte; questa non è una promessa di completare l'intera valutazione entro due giorni.[10]

Un processo può soddisfare ogni obiettivo di risposta impiegando molto più tempo per essere risolto. La giustificazione di una determinata durata dipende dalle richieste e dalle prove effettive. Un operatore non può valutare il rischio di esecuzione solo dalla velocità di risposta.

Un'autorizzazione più rapida non equivale alla libertà da requisiti di autorizzazione non necessari.

L’appartenenza non rende il registro il principale del membro

Un membro di RIR ha diverse relazioni separate: con i propri clienti, fornitori, investitori e registro. Farli crollare in “comunità” oscura chi ha assunto quale impegno e chi sopporta quale perdita.

Un impiegato tecnico può essere autorizzato a mantenere i registri anagrafici senza essere autorizzato a delegare la strategia di approvvigionamento della società. La portata di qualsiasi autorità deve essere stabilita dalla nomina o dall'accordo effettivo. La partecipazione alla discussione non sostituisce l’indagine.

Allo stesso modo, l’adesione non significa che ogni altro membro abbia il diritto di approvare l’investimento di un operatore. I concorrenti commerciali possono condividere un sistema di riferimento tecnico senza condividere un comitato di investimento.

La fonte pratica della leva finanziaria del registro è la sostituzione. L'operatore può ottenere lo stesso aggiornamento riconosciuto da un altro fornitore preservando la risorsa e la sua continuità? Oppure deve abbandonare l'operazione, sostituire le risorse o accettare una diversa posizione operativa?

Acquistare un bene diverso non equivale a sostituire l'amministratore del bene già stipulato.

Questa distinzione è centrale nell’argomentazione sulla portabilità nella Nota 67: la portabilità a livello di risorsa riguarda la registrazione e la prova del controllo, non semplicemente lo spostamento dell’appartenenza o dell’indirizzo legale di una società.[11]

Una piccola istituzione può controllare una dipendenza importante. Il potere di mercato viene valutato attraverso vincoli competitivi e alternative, non attraverso il conteggio del personale. La Commissione australiana per la concorrenza e i consumatori identifica esplicitamente le barriere all'ingresso e la libertà dai vincoli dei clienti o dei concorrenti come considerazioni rilevanti.[12]

La possibilità di trattenere un aggiornamento costituisce un effetto leva pratico. Di per sé non stabilisce un diritto legale a ogni condizione imposta attraverso tale leva.

Esposizione legale: contestare sia la condotta che la regola

Il principio di responsabilità è semplice: l'ente che ostacola illecitamente il commercio deve rispondere del danno economico risarcibile che il suo comportamento cagiona. La legislazione australiana sulla concorrenza prevede espressamente una via di risarcimento per le perdite causate dalla violazione delle norme sulla concorrenza.[13]

Una causa ha ancora bisogno di una causa di azione, giurisdizione, causalità e prova. L’argomentazione architettonica contro l’approvazione basata sui bisogni non sostituisce questi elementi. Identifica ciò che dovrebbe essere contestato; la legge determina il rimedio disponibile.

Si tratta di due diverse controversie. Il primo riguarda una condotta che si discosta da un contratto o da un impegno applicabile. L'altro riguarda una restrizione che potrebbe essere di per sé illegittima anche quando il personale la applica esattamente come scritto.

Obblighi contrattuali e affidamento

Il contratto di adesione pubblicato di APNIC richiede che fornisca diritti e servizi in conformità con il programma di adesione e altri documenti di APNIC. L'accordo seleziona anche la legge e i tribunali del Queensland, soggetto al documento di risoluzione delle controversie.[14]

Il fascicolo legale del membro dovrebbe quindi identificare l’accordo effettivamente firmato, i documenti incorporati e l’approvazione specifica. Il Registro ha richiesto qualcosa che non era richiesto da quegli strumenti? Ha riaperto un accertamento in merito all'impegno applicabile? Non ha adempiuto ad un obbligo scaduto?

Queste sono questioni di costruzione e prestazione contrattuale, non semplicemente se un richiedente è rimasto educato in una richiesta di supporto.

I danni contrattuali normalmente confrontano la posizione effettiva del ricorrente con la posizione che una corretta prestazione avrebbe prodotto, fatti salvi i limiti applicabili, comprese la lontananza e l’attenuazione. Essi non si limitano automaticamente al prezzo del servizio amministrativo.[15]

Basarsi su un impegno esistente per mitigare l’esposizione non significa ammettere che l’approvazione basata sui bisogni sia giustificata come architettura permanente. Gli operatori possono far rispettare gli obblighi odierni contestando la progettazione che li ha resi necessari.

Potere di mercato e danno alla concorrenza

La sezione 46 del Competition and Consumer Act australiano del 2010 vieta la condotta di una società con un notevole potere di mercato laddove abbia lo scopo, l'effetto o il probabile effetto di ridurre sostanzialmente la concorrenza in un mercato coperto dalla sezione.[16]

L’indagine deve identificare il mercato rilevante e la sua connessione con i servizi del registro. Deve esaminare i sostituti, le barriere all'ingresso e le conseguenze sulla concorrenza della restrizione. Il solo inconveniente dell’operatore non dimostra una violazione del diritto della concorrenza. L'ACCC chiarisce la distinzione: detenere potere di mercato non è di per sé illegale e il rifiuto di contrattare non è automaticamente vietato.[12]

Un’affermazione seria porrebbe la domanda se le condizioni contestate impediscano ad operatori altrimenti capaci di entrare o espandersi, escludano un modello di offerta concorrente o limitino la mobilità delle risorse in modi che compromettono materialmente la concorrenza. Queste sono ipotesi da verificare attraverso transazioni, prove dei clienti e analisi di mercato, non risultati stabiliti da questo saggio.

Il paragone rilevante non è “nessun coordinamento”. Si tratta di coordinamento con controlli autenticati e registrazioni accurate, ma senza la restrizione delle esigenze commerciali contestate. Questo confronto verifica se la restrizione aggiuntiva apporta qualcosa di necessario o semplicemente limita la partecipazione.

Qualora siano accertate la violazione e il danno previsti dalla legge, l'articolo 82 consente il procedimento di risarcimento dei danni. L'articolo 80 prevede un meccanismo ingiuntivo per le contravvenzioni rilevanti.[13] Un membro non è tenuto a considerare una discussione politica interna come l’unico luogo concepibile per contestare una restrizione commerciale.

La clausola di esclusione è un’altra domanda, non la risposta

L’accordo di APNIC mira a un’ampia esclusione di responsabilità, nella misura consentita dalla legge e soggetto a specifiche eccezioni. Allo stesso tempo impone ai membri di indennizzarlo per le perdite derivanti dalle loro violazioni.[14]

La formulazione stabilisce l’allocazione del rischio ricercata dall’ente. La sua esecutività e applicazione a una particolare richiesta restano da testare.

Per i contratti standard australiani ammissibili per le piccole imprese, il regime delle clausole contrattuali abusive è particolarmente rilevante. Il quadro post-novembre 2023 comprende le imprese con meno di 100 dipendenti o fatturato annuo inferiore a A $ 10 milioni, soggetto ai requisiti contrattuali e di inizio. Esamina il significativo squilibrio, la necessità di proteggere interessi legittimi e il danno. Un tribunale considera il contratto nel suo insieme; un termine poco attraente non è automaticamente invalido.[17]

Un operatore dovrebbe esaminare un presunto veto commerciale insieme alla pretesa capacità di modificare le proprie condizioni, l'uscita disponibile e la limitazione del rimedio. Il loro effetto combinato conta più di qualsiasi clausola letta isolatamente.

La difesa non può finire con “hai firmato”. Allo stesso modo, l’affermazione non può terminare con “non avevamo alternative”. Entrambi devono essere testati rispetto all’accordo effettivo e alla legge applicabile.

Gli istituti tecnici privati hanno già dovuto affrontare responsabilità in passato

L’affermazione più ampia secondo cui la competenza tecnica o lo status di organizzazione no-profit sottrae la condotta commerciale al controllo legale è già stata testata altrove.

Dentro Società americana degli ingegneri meccanici contro Hydrolevel Corp., 456 U.S. 556 (1982), la Corte Suprema degli Stati Uniti ha ritenuto l'organizzazione no-profit di standardizzazione civilmente responsabile ai sensi della legge antitrust per le violazioni antitrust dei suoi agenti commesse con apparente autorità. Nei confronti di un prodotto concorrente era stata utilizzata un'interpretazione tecnica.[18]

Dentro Tubo Alleato & Conduit Corp. contro Indian Head, Inc., 486 U.S. 492 (1988), la Corte ha respinto l’immunità antitrust di Noerr per la manipolazione da parte di un produttore di un processo basato su standard privati. L’influenza dell’associazione e l’adozione del suo codice da parte delle autorità pubbliche non hanno trasformato la condotta privata contestata in un’azione governativa protetta.[19]

Nessuno dei due giudizi determina la validità di un test necessario per RIR. Stabiliscono che il meccanismo degli standard privati ​​non è un porto sicuro dal punto di vista legale generale. Il caso di un operatore deve dimostrare la condotta rilevante, non prendere in prestito l’esito di una controversia diversa.

L'assenza di un'impugnazione accolta di una determinata pratica di registro non può essere trattata come una sentenza che la conferma. La mancata esecuzione è una circostanza, non un'immunità.

La perdita appartiene a un file di prove

Un ritardo del registro dovrebbe essere analizzato attraverso il percorso critico dell’operatore.

Supponiamo che un operatore abbia impegnato 2 milioni di dollari di fondi presi in prestito che non possono essere restituiti o distribuiti durante un'ulteriore trattenuta di sessanta giorni. Ad un tasso di finanziamento annuo presunto del 10%, l'interesse semplice per quel periodo è pari a circa US$ 32.877. Questo è un esempio, non una perdita di trasferimento osservata o una quotazione di finanziamento attuale.

Una vera e propria denuncia consentirebbe di stabilire se il denaro è stato effettivamente vincolato, quali sono stati gli interessi e se la condotta contestata ha causato il termine aggiuntivo. Il capitale rimasto liberamente disponibile non può essere trattato come intrappolato semplicemente per ampliare la richiesta.

La stessa disciplina si applica ai costi dell'indirizzo sostitutivo, all'implementazione riprogrammata e alla perdita di affari con i clienti. La perdita di entrate non significa automaticamente perdita di profitto. Il prezzo d'acquisto non è automaticamente una perdita se l'acquirente trattiene il suo denaro. È necessario tenere conto dei costi evitati e della mitigazione riuscita.[15]

La documentazione decisiva collega quattro cose: i requisiti e le prove; l’azione del registro e il motivo indicato; l'operazione che altrimenti sarebbe andata avanti; e le conseguenze finanziarie incrementali.

Conservare le versioni delle regole e dell'approvazione su cui si fa affidamento. Separare il tempo impiegato per ottenere prove di autenticazione mancanti dal tempo impiegato per rispondere a domande relative a esigenze commerciali. Stabilire quando il venditore, il finanziamento e l’implementazione a valle erano pronti. Registra gli ostacoli indipendenti con la stessa attenzione di quelli creati dal registro.

Per un'affermazione relativa alla concorrenza, aggiungere prove degli effetti oltre un bilancio: se la scelta, l'ingresso o l'espansione del cliente sono stati compromessi. Per un reclamo contrattuale, identificare lo specifico obbligo violato. Le affermazioni possono sovrapporsi di fatto senza diventare intercambiabili giuridicamente.

Soprattutto, non confondere un'eventuale approvazione con l'assenza di perdite. Un onere di finanziamento già pagato o un'opportunità commerciale realmente persa non scompaiono con la chiusura del ticket.

L'importo deve essere dimostrato. L'istituzione non dovrebbe essere esentata dal rispondere.

La responsabilità non acquista il diritto di governare

Fermarsi al risarcimento è una trappola.

Un registro potrebbe accettare maggiori responsabilità pur mantenendo lo stesso veto commerciale non necessario. Ciò comporterebbe alcune conseguenze. Non risolverebbe il problema dell’autorità.

La mia posizione non è che RIRs possa approvare i nostri piani aziendali una volta che siano dotati di un'assicurazione sufficiente. Il fatto è che l'approvazione del business plan non rientra nella funzione comune di coordinamento. La responsabilità riguarda il danno già causato; l'architettura riguarda la rimozione del meccanismo che può causarla nuovamente.

I tre principi rimangono i vincoli di progettazione. Specifica iniziale minima limita le norme comuni ai requisiti verificabili di unicità, controllo, sicurezza e interoperabilità. Decisione futura localizzata lascia gli investimenti, i tempi di realizzazione e gli accordi commerciali al di fuori di tali norme comuni. Adozione volontaria impedisce che le preferenze istituzionali successive diventino obbligatorie semplicemente attraverso la pubblicazione.[1]

L’obiettivo a lungo termine è uno Stato portabile e verificabile in modo indipendente, non un comitato sostitutivo che somministri la stessa verifica dei bisogni. La validità ordinaria non dovrebbe richiedere il parere di un’istituzione permanente sul piano commerciale di un operatore.

Tale obiettivo comporta obblighi di ingegneria. È necessario risolvere l'autenticazione, le storie contrastanti, le chiavi compromesse, la riproduzione, la successione sicura e i limiti di compatibilità. La Nota 64 riconosce espressamente i rischi di sicurezza e frammentazione; non promette che la decentralizzazione elimini ogni modalità di fallimento.[1]

Durante la transizione, i registri esistenti possono continuare a mantenere utili registri e servizi di pubblicazione. Tali funzioni dovrebbero rimanere separabili dall’aggiudicazione commerciale. La replica di un database da sola non è sufficiente per la successione RPKI: anche la firma, il certificato e la continuità del componente richiedono una transizione operativa. Tale distinzione è sviluppata nella nota 70.[20]

L’obiettivo non è rimuovere le prove. Si tratta di rimuovere l’inutile discrezionalità del conservatore del registro su ciò che le prove possono descrivere.

La conclusione dell’operatore

Per un ISP, un operatore di telecomunicazioni o un altro operatore di rete, la questione non è se un dipartimento di approvazione basato sulle esigenze possa diventare più gradevole. La questione è se un fornitore di coordinamento debba occuparsi del punto decisionale.

Sosteniamo i costi di acquisizione, capacità inutilizzata, implementazione e consegna ai clienti. Il compito del registro non è quello di sostituire le sue previsioni con le nostre. Il suo ruolo utile è quello di rendere leggibile il controllo e rendere affidabili i trasferimenti senza diventare il principale commerciale.

La necessità di base non è una prova del controllo. La pre-approvazione non è la fonte del diritto di investimento di un operatore. L’adesione non è una delega degli affari del membro al suo registratore.

Qualora l'ostruzione perseguibile causi un danno economico, l'istituzione responsabile dovrebbe affrontare il reclamo secondo il diritto comune. Ciò non legittima l’ostruzione una volta che vi sia fissato un prezzo.

Conserva le prove. Preservare unicità e continuità. Eliminare il veto commerciale.

Le nostre reti hanno bisogno di dati affidabili. Non hanno bisogno del permesso di un registro per avere un futuro.

Fonti e documentazione storica

Le fonti politiche di seguito stabiliscono i requisiti pubblicati e registrano il dibattito, non i risultati giudicati secondo cui un particolare registro ha agito illegalmente. Le autorità giudiziarie individuano prove e rimedi applicabili; l'analisi non riporta un giudizio che invalidi la valutazione del trasferimento basato sui bisogni di RIR. I documenti sono stati esaminati il ​​18 settembre 2026. Le date seguenti identificano il documento o l'evento, anziché presupporre che una pagina web corrente descriva ogni transazione precedente.

[1]: Lu Heng, Nota 64: Specifica minima iniziale, Decisione futura localizzata e Adozione volontaria

[Nota 65: Primazia del codice in esecuzione]

[Nota 72: Carta dei diritti di coordinamento dell’unicità] 1 luglio 2026, in particolare l'articolo VI. I principi autoriali sono stati presi dalla fornitura Heng.lu nota l'esportazione completa, esportato il 3 luglio 2026; questi principi costituiscono il quadro analitico, non le affermazioni giudiziarie.

[2]: R. Housley, J. Curran, G. Huston e D. Conrad, RFC 7020: il sistema di registro dei numeri Internet, agosto 2013, in particolare la sezione 2. Descrive la gestione delle risorse finite, l'allocazione gerarchica e la registrazione; si tratta di una descrizione tecnica storica, non di un giudizio sulla responsabilità del trasferimento privato.

[3]: APNIC, APNIC Criteri risorsa numero Internet, APNIC-127, versione 015, 20 febbraio 2025, sezioni 11.1.3 e 11.2.3. Pagina contrassegnata come attiva al momento della revisione.

[4]: ARIN, Manuale sulla politica delle risorse numeriche, sezioni 8.5.2–8.5.7. La pagina recuperata mostrava “Versione 2025.1 – 3 marzo 2026”; entrambi gli elementi di quella voce sono qui preservati senza riconciliarli silenziosamente. L’ammissibilità iniziale della dimensione minima, i trasferimenti maggiori/aggiuntivi e i criteri alternativi sono disposizioni separate.

[5]: MATURO, Politiche di trasferimento delle risorse RIPE, ottobre 2023, sezioni 2 e 3.2. Nota sull'identificatore di archivio: l'URL recuperato termina con "ripe-807.pdf", mentre la copertina del PDF stampa "ID documento: ripe-806". La policy è quindi qui identificata dal titolo, dalla data, dalle sezioni e dall'URL di recupero. Questa fonte è stata controllata visivamente su tutte e tre le pagine.

[6]: APNIC 31, Hong Kong, Sessioni SIG sulla politica 1 & 2 trascrizione, 2011, discussione sui requisiti relativi alle esigenze di trasferimento. Geoff Huston ha esplicitamente identificato il suo intervento come un contributo individuale. Le parole citate di Nigel Titley riguardano il precedente compromesso politico del RIPE, non una sentenza legale o una dichiarazione di tutta la politica RIPE successiva.

[7]: APNIC, prop-118: Nessuna policy necessaria nella regione APNIC, cronologia delle proposte: discussione APNIC 44 il 14 settembre 2017; abbandono il 28 febbraio 2019.

[8]: Segreteria APNIC, Discussione comunitaria sulla prop-118, riepilogo della discussione di APNIC 44 e dei contributi alla mailing list, settembre 2017. I punti di sostegno e di opposizione elencati sono argomenti registrati. La dichiarazione di rifiuto si riferisce ai dodici mesi precedenti in quella discussione storica; non è una statistica attuale o una misura del danno commerciale totale.

[9]: APNIC, Guida al trasferimento IPv4, “Pre-approvazione del trasferimento” e disposizioni in scadenza, revisionate il 18 settembre 2026.

[10]: ARIN, Invio di una richiesta di pre-approvazione del trasferimento, valutazione della necessità prevista, nuova verifica, tempi di risposta alla revisione e durata dell'approvazione, revisionati il 18 settembre 2026.

[11]: Lu Heng, Nota 67: Quando la compagnia idrica dice che la tua casa le appartiene, 4 giugno 2026. Portabilità a livello di risorsa distinta dalla migrazione dell'appartenenza nell'esportazione delle note fornite.

[12]: Commissione australiana per la concorrenza e i consumatori, Abuso del potere di mercato, rivisto il 18 settembre 2026. Potere di mercato, vincoli competitivi, rifiuto di negoziare e restrizioni sui fattori produttivi essenziali.

[16]: Australia, Legge sulla concorrenza e sui consumatori del 2010, sezione 46, compilazione datata 27 agosto 2026. I requisiti di connessione al mercato e di riduzione sostanziale della concorrenza devono essere stabiliti per una determinata rivendicazione.

[13]: Australia, Legge sulla concorrenza e sui consumatori del 2010, sezioni 80 e 82, compilazione del 27 agosto 2026. Rilevanti ingiunzioni e procedimenti di risarcimento danni privati; lo sgravio dipende dalle condizioni di legge e dai fatti.

[14]: APNIC, Contratto di adesione, clausole 3.1, 3.3, 5.2 e 5.3, revisionato il 18 settembre 2026. Questo è il modello pubblicato; il ricorrente deve stabilire quali accordi sottoscritti e documenti incorporati regolano il proprio rapporto.

[17]: Commissione australiana per la concorrenza e i consumatori, Contratti, clausole contrattuali abusive, copertura per le piccole imprese e modifiche a partire dal 9 novembre 2023. Le regole di inizio, i requisiti del modulo standard, le esclusioni legali, l'applicazione territoriale e le circostanze di ciascun contratto richiedono un esame separato.

[15]: Corte Suprema del Nuovo Galles del Sud, documento sulla misura del danno per inadempimento contrattuale, Trimestrale di diritto commerciale, marzo–maggio 2025, in particolare la discussione del principio compensativo, della prestazione controfattuale, della lontananza, della mitigazione e della prova del danno. Questo è materiale esplicativo ospitato in sede giudiziaria, non un caso RIR.

[18]: Corte Suprema degli Stati Uniti, American Society of Mechanical Engineers, Inc. contro Hydrolevel Corp., 456 U.S. 556, 1982, in particolare pp. 565–576. Sentenza primaria riprodotta da Justia. Affronta la responsabilità antitrust degli agenti che agiscono con apparente autorità; non è una decisione riguardante un RIR.

[19]: Corte Suprema degli Stati Uniti, Tubo Alleato & Conduit Corp. contro Indian Head, Inc., 486 U.S. 492, 1988, in particolare pp. 499–511. Sentenza primaria riprodotta da Justia. Riguarda i limiti dell'immunità della Noerr per la condotta normativa privata contestata, non una regola generale che invalida le norme tecniche.

[20]: Lu Heng, Nota 70: L'errore della continuità del registro: proteggere il registro, non il gatekeeper, 24 giugno 2026. Continuità della funzione anagrafica, isolamento delle controversie e successione RPKI, dall'esportazione delle note fornite.

---

Lu Heng (卢恒) · Note 74 · https://heng.lu/it/need-base-pre-approval-rir-ipv4-transfer-operator-rights-liability/ · CC BY 4.0

Lu Heng (卢恒) ha formulato la teoria dell’Internet decentralizzata, un punto di svolta nella storia di Internet.
