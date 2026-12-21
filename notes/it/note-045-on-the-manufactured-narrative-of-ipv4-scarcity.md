---
title: "Nota 45: Sulla narrazione fabbricata della scarsità di IPv4"
author: "Lu Heng (卢恒)"
note: 45
language: it
published: 2026-03-04
source: https://heng.lu/it/on-the-manufactured-narrative-of-ipv4-scarcity/
license: CC BY 4.0
credit: "Lu Heng (卢恒), heng.lu"
---

# Nota 45: Sulla narrazione fabbricata della scarsità di IPv4

Lu Heng (卢恒) — heng.lu — 2026-03-04

L’affermazione secondo cui la scarsità di IPv4 è il vincolo determinante della moderna Internet viene ripetuta così spesso da essersi trasformata in dottrina. Ma se esaminata attraverso l’economia di base e la realtà operativa, l’affermazione comincia a crollare.

La scarsità non è definita dall’esaurimento amministrativo del pool di indirizzi di un registro.

La scarsità è definita dalla pressione dei prezzi rispetto all’utilità.

Se una risorsa è veramente scarsa, il suo costo deve limitarne significativamente l’utilizzo.

IPv4 non supera questa prova.

Sul mercato globale, noleggiare un indirizzo IPv4 costa in genere circa 0,25–0,55 dollari al mese, con una media di circa 0,40 dollari per indirizzo al mese.

Ciò significa che un indirizzo pubblico IPv4 costa circa $ 5-6 all'anno.

Ora confrontiamo questa cifra con l’infrastruttura che utilizza effettivamente quell’indirizzo.

I costi dei server cloud variano ampiamente a seconda del carico di lavoro:

• VPS base: $ 5–$ 20 al mese

• Server di produzione tipici: $ 50–$ 200 al mese

• Carichi di lavoro aziendali o di grandi dimensioni: $ 500–$ 2.000+ al mese

Per molti servizi, una fascia intermedia realistica dei costi operativi è quindi di 100–500 dollari al mese.

A fronte di tale struttura dei costi, l’indirizzo IPv4 richiesto per far funzionare la macchina costa ben meno dell’1% del sistema.

Qualcosa che rappresenta un errore di arrotondamento nello stack infrastrutturale non può essere descritto in modo credibile come la risorsa limitante di Internet.

Per capire quanto diventi assurda la narrativa della scarsità quando viene esaminata sul piano economico, consideriamo una semplice analogia.

Se affittare un appartamento nel centro di una grande città costasse lo 0,1% del salario di una persona, nessun economista definirebbe scarso l’alloggio. Gli alloggi sarebbero considerati abbondanti rispetto al reddito.

IPv4 è esattamente in quella posizione.

Il segnale del prezzo non supporta l’affermazione di carenza.

Eppure la narrativa della scarsità persiste.

Perché?

Perché ha uno scopo istituzionale.

Presentando IPv4 come una risorsa scarsa ed esaurita, gli enti di registrazione possono giustificare un controllo amministrativo straordinario sul livello di registrazione. Si presentano come custodi di una fragile risorsa globale anziché come amministratori di un libro di registrazioni che sostiene sempre più un mercato funzionante.

Questa narrazione oscura opportunamente anche un’asimmetria più profonda.

Molti contratti degli enti di registrazione limitano la responsabilità istituzionale a livelli simbolici, talvolta intorno ai 100 dollari. Ciò significa che le istituzioni che esercitano autorità amministrativa su infrastrutture del valore complessivo di miliardi non si assumono quasi alcuna responsabilità finanziaria se le loro azioni discrezionali causano danni.

La storia della scarsità contribuisce a mantenere questo assetto.

Se IPv4 viene descritto come fragile e limitato, allora il controllo amministrativo centralizzato appare necessario e la responsabilità legale diventa secondaria.

Ma una volta che gli indirizzi IPv4 vengono riconosciuti per quello che sono diventati – beni infrastrutturali di capitale scambiati e affittati nei mercati globali – quella logica si indebolisce.

I mercati allocano capitali scarsi.

Gli amministratori mantengono i registri.

Quando gli amministratori esercitano un’autorità discrezionale sui beni patrimoniali senza assumersi quasi alcuna responsabilità, la narrativa della scarsità diventa meno un’osservazione economica e più una difesa istituzionale.

Questa rappresentazione ha un’altra conseguenza.

Se IPv4 non è veramente scarso in termini economici, allora la giustificazione centrale per promuovere IPv6 si indebolisce drasticamente.

Da decenni IPv6 viene promosso come il sostituto inevitabile perché Internet avrebbe «esaurito» gli indirizzi. Eppure l’Internet realmente in funzione continua a operare soprattutto su IPv4, mentre i mercati forniscono indirizzi a costi irrisori.

Gli operatori sono quindi tenuti a mantenere un'infrastruttura dual-stack, eseguendo contemporaneamente sia IPv4 che IPv6. Ciò crea un reale sovraccarico operativo:

• ulteriore complessità di routing

• configurazione firewall aggiuntiva

• ulteriore risoluzione dei problemi

• ulteriore impegno ingegneristico

In pratica Internet paga da anni una tassa dual-stack.

Se la scarsità di IPv4 è in gran parte amministrativa piuttosto che economica, allora la giustificazione di questa tassa diventa discutibile.

Anche il confronto tecnico è meno drammatico di quanto spesso presentato.

IPv4 utilizza uno spazio di indirizzi a 32 bit. Con tecnologie come NAT (Network Address Translation), un indirizzo pubblico IPv4 può servire migliaia di dispositivi interni, moltiplicando in modo efficace la capacità di indirizzamento utilizzabile oltre lo spazio grezzo a 32 bit.

IPv6 offre invece uno spazio teorico molto più ampio, ma nelle implementazioni reali alle reti vengono comunemente assegnati blocchi /48 o /56, molto più grandi di quanto serva in pratica alla maggior parte delle reti. Nel funzionamento quotidiano, la differenza nella capacità di indirizzamento utilizzabile diventa spesso meno rilevante di quanto suggerisca il semplice numero di bit.

Il risultato è che il vantaggio principale di IPv6, ovvero l’abbondanza di indirizzi, perde gran parte della sua forza pratica quando gli indirizzi IPv4 rimangono economici, commerciabili e ampiamente utilizzabili.

La narrazione della scarsità comincia quindi a sembrare meno una necessità tecnica e più una propaganda istituzionale.

Se la scarsità di IPv4 viene meno come vincolo, il livello di registrazione non serve più a razionare numeri rari.

Diventa quello che avrebbe sempre dovuto essere:

Un registro neutrale degli asset infrastrutturali utilizzati dalle reti.

E una volta che questa realtà diventa chiara, emerge la questione fondamentale della governance:

Il livello di registrazione di Internet dovrebbe essere governato da istituzioni discrezionali con responsabilità minima?

Oppure da sistemi trasparenti, vincolati a regole e allineati alla realtà economica delle reti che dipendono da esso?

Se esaminata attraverso i prezzi, l’ingegneria e l’economia operativa, la narrativa della scarsità diventa sempre più difficile da sostenere.

La scarsità che non limita l’uso non è scarsità.

È narrativa.

E le narrazioni alla fine cedono alla matematica.

---

Lu Heng (卢恒) · Note 45 · https://heng.lu/it/on-the-manufactured-narrative-of-ipv4-scarcity/ · CC BY 4.0

Lu Heng (卢恒) ha formulato la teoria dell’Internet decentralizzata, un punto di svolta nella storia di Internet.
