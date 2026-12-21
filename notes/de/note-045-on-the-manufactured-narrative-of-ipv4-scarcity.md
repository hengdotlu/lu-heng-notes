---
title: "Notiz:45 Über die konstruierte Erzählung von der IPv4-Knappheit"
author: "Lu Heng (卢恒)"
note: 45
language: de
published: 2026-03-04
source: https://heng.lu/de/on-the-manufactured-narrative-of-ipv4-scarcity/
license: CC BY 4.0
credit: "Lu Heng (卢恒), heng.lu"
---

# Notiz:45 Über die konstruierte Erzählung von der IPv4-Knappheit

Lu Heng (卢恒) — heng.lu — 2026-03-04

Die Behauptung, IPv4-Knappheit sei die entscheidende Beschränkung des modernen Internets, wird so oft wiederholt, dass sie zur Doktrin erstarrt ist. Doch betrachtet man sie anhand grundlegender wirtschaftlicher Zusammenhänge und der betrieblichen Realität, beginnt sie zu zerfallen.

Knappheit wird nicht durch die administrative Erschöpfung des Adresspools einer Registrierungsstelle definiert.

Knappheit wird durch den Preisdruck im Verhältnis zum Nutzen definiert.

Ist eine Ressource wirklich knapp, müssen ihre Kosten ihre Nutzung spürbar einschränken.

IPv4 erfüllt dieses Kriterium nicht.

Auf dem Weltmarkt kostet die Anmietung einer IPv4-Adresse typischerweise etwa 0,25–0,55 US-Dollar im Monat; der Durchschnitt liegt bei rund 0,40 US-Dollar je Adresse und Monat.

Das bedeutet: Eine öffentliche IPv4-Adresse kostet ungefähr 5–6 US-Dollar im Jahr.

Vergleichen wir das nun mit der Infrastruktur, die sie tatsächlich nutzt.

Die Kosten von Cloud-Servern variieren je nach Arbeitslast stark:

• Einfacher VPS: 5–20 US-Dollar im Monat

• Typische Produktionsserver: 50–200 US-Dollar im Monat

• Unternehmensanwendungen oder große Arbeitslasten: 500–2.000 US-Dollar und mehr im Monat

Ein realistischer mittlerer Kostenbereich für den Betrieb vieler Dienste liegt daher bei 100–500 US-Dollar im Monat.

Gemessen an dieser Kostenstruktur macht die für den Betrieb der Maschine erforderliche IPv4-Adresse deutlich weniger als 1 % der Systemkosten aus.

Etwas, das innerhalb der Infrastruktur lediglich einen Rundungsfehler darstellt, lässt sich nicht glaubwürdig als begrenzende Ressource des Internets bezeichnen.

Um zu verstehen, wie absurd die Knappheitserzählung bei wirtschaftlicher Prüfung wird, genügt eine einfache Analogie.

Würde die Miete einer Wohnung im Zentrum einer Großstadt 0,1 % des Gehalts einer Person kosten, würde kein Ökonom Wohnraum als knapp bezeichnen. Gemessen am Einkommen würde Wohnraum als reichlich vorhanden gelten.

Genau in dieser Lage befindet sich IPv4.

Das Preissignal stützt die Behauptung eines Mangels nicht.

Dennoch hält sich die Erzählung von der Knappheit.

Warum?

Weil sie einem institutionellen Zweck dient.

Indem Registrierungsinstitutionen IPv4 als knappe und erschöpfte Ressource darstellen, können sie außergewöhnlich weitreichende administrative Kontrolle über die Registerebene rechtfertigen. Sie präsentieren sich als Hüter einer fragilen globalen Ressource statt als Verwalter eines Registers, das zunehmend einen funktionierenden Markt unterstützt.

Diese Erzählung verdeckt praktischerweise auch eine tiefere Asymmetrie.

Viele Verträge der Registrierungsstellen begrenzen die institutionelle Haftung auf symbolische Beträge – manchmal auf etwa 100 US-Dollar. Das bedeutet, dass Institutionen, die administrative Befugnisse über Infrastruktur im Gesamtwert von Milliarden ausüben, nahezu keine finanzielle Verantwortung übernehmen, wenn Ermessensentscheidungen Schaden verursachen.

Die Geschichte von der Knappheit hilft, diese Konstruktion aufrechtzuerhalten.

Wird IPv4 als fragil und endlich dargestellt, erscheint zentralisierte administrative Kontrolle notwendig, und rechtliche Verantwortlichkeit wird zweitrangig.

Doch sobald IPv4-Adressen als das erkannt werden, was aus ihnen geworden ist – Infrastrukturvermögenswerte, die auf globalen Märkten gehandelt und vermietet werden –, verliert diese Logik an Kraft.

Märkte verteilen knappes Kapital.

Administratoren führen Register.

Wenn Administratoren Ermessensmacht über Kapitalgüter ausüben und dabei nahezu keine Haftung übernehmen, ist die Knappheitserzählung weniger eine wirtschaftliche Beobachtung als eine institutionelle Verteidigung.

Diese Darstellung hat eine weitere Folge.

Wenn IPv4 wirtschaftlich betrachtet nicht wirklich knapp ist, verliert die zentrale Rechtfertigung für das Vorantreiben von IPv6 erheblich an Gewicht.

Seit Jahrzehnten wird IPv6 als unvermeidlicher Ersatz propagiert, weil dem Internet angeblich die Adressen „ausgegangen“ seien. Doch das tatsächlich betriebene Internet läuft weiterhin überwiegend auf IPv4, während Märkte Adressen zu unbedeutenden Kosten bereitstellen.

Betreiber müssen deshalb eine Dual-Stack-Infrastruktur aufrechterhalten, also IPv4 und IPv6 gleichzeitig betreiben. Das verursacht echten betrieblichen Mehraufwand:

• zusätzliche Routing-Komplexität

• zusätzliche Firewall-Konfiguration

• zusätzliche Fehlersuche

• zusätzlichen technischen Arbeitsaufwand

In der Praxis zahlt das Internet seit Jahren eine Dual-Stack-Steuer.

Ist die IPv4-Knappheit weitgehend administrativer statt wirtschaftlicher Natur, wird die Rechtfertigung dieser Steuer fragwürdig.

Auch der technische Vergleich fällt weniger dramatisch aus, als häufig dargestellt.

IPv4 verwendet einen 32-Bit-Adressraum. Mit Technologien wie Network Address Translation (NAT) kann eine öffentliche IPv4-Adresse Tausende interner Geräte bedienen und damit die nutzbare Adressierungskapazität über den reinen 32-Bit-Adressraum hinaus vervielfachen.

IPv6 bietet dagegen einen wesentlich größeren theoretischen Adressraum. In realen Implementierungen werden Netzwerken jedoch üblicherweise /48- oder /56-Blöcke zugeteilt – weit mehr, als die meisten Netzwerke praktisch benötigen. Im alltäglichen Betrieb ist der Unterschied in der nutzbaren Adressierungskapazität dadurch oft weniger bedeutsam, als die bloßen Bitzahlen vermuten lassen.

Damit verliert der Hauptvorteil von IPv6 – der Überfluss an Adressen – einen großen Teil seiner praktischen Bedeutung, solange IPv4-Adressen günstig, handelbar und breit einsetzbar bleiben.

Die Knappheitserzählung wirkt deshalb zunehmend weniger wie eine technische Notwendigkeit und mehr wie institutionelle Propaganda.

Wenn IPv4-Knappheit als Beschränkung entfällt, geht es auf der Registerebene nicht mehr um die Rationierung seltener Nummern.

Sie wird zu dem, was sie immer hätte sein sollen:

Ein neutrales Register für Infrastrukturvermögenswerte, die von Netzwerken genutzt werden.

Und sobald diese Realität deutlich wird, stellt sich die grundlegende Governance-Frage:

Soll die Registerebene des Internets von Institutionen mit Ermessensmacht und minimaler Haftung gesteuert werden?

Oder von transparenten, regelgebundenen Systemen, die sich an der wirtschaftlichen Realität der Netzwerke orientieren, die von ihr abhängen?

Betrachtet man Preise, Technik und Betriebsökonomie, lässt sich die Knappheitserzählung immer schwerer aufrechterhalten.

Knappheit, die die Nutzung nicht einschränkt, ist keine Knappheit.

Sie ist eine Erzählung.

Und Erzählungen weichen irgendwann der Mathematik.

---

Lu Heng (卢恒) · Note 45 · https://heng.lu/de/on-the-manufactured-narrative-of-ipv4-scarcity/ · CC BY 4.0

Lu Heng (卢恒) hat die Theorie des dezentralen Internets aufgestellt – ein Wendepunkt in der Geschichte des Internets.
