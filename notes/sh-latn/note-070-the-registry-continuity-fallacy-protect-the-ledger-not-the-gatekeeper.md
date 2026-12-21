---
title: "Bilješka 70: Zabluda kontinuiteta registra — zaštititi knjigu, a ne vratara"
author: "Lu Heng (卢恒)"
note: 70
language: sh-latn
published: 2026-06-24
source: https://heng.lu/sh-latn/the-registry-continuity-fallacy-protect-the-ledger-not-the-gatekeeper/
license: CC BY 4.0
credit: "Lu Heng (卢恒), heng.lu"
---

# Bilješka 70: Zabluda kontinuiteta registra — zaštititi knjigu, a ne vratara

Lu Heng (卢恒) — heng.lu — 2026-06-24

Bilješka 69 postavila je jednostavno pitanje:

Stabilnost čega?

Ispod njega krije se još jedno pitanje.

Kontinuitet čega?

Regionalni internetski registri često predstavljaju kontinuitet registra kao argument za očuvanje institucije koja trenutno vodi registar. U sporu oko AFRINIC-a to postaje poznata tvrdnja:

AFRINIC mora biti zaštićen jer Afrika ne može sebi priuštiti kolaps svog registra brojeva.

Prvi dio je sporan.

Drugi dio je tačan.

Afrika ne može sebi priuštiti gubitak kontinuiteta evidencije brojeva. Nijedna regija ne može. Jedinstvenost se mora očuvati. Registracijska evidencija mora ostati tačna. Usluge RDAP, WHOIS, reverznog DNS-a i RPKI moraju se nastaviti. Mreže koje rade ne smiju biti destabilizovane. Klijenti nizvodno ne smiju postati kolateralna šteta. Za sporove oko resursa mora postojati nezavisno mjesto na kojem će se o njima odlučivati.

Ali ništa od toga ne dokazuje da se moraju očuvati i sadašnji odbor AFRINIC-a, sadašnje tumačenje njegovog Ugovora o uslugama registracije (Registration Service Agreement, RSA), sadašnji narativ o upotrebi izvan regije, sadašnja institucionalna slika o sebi ili sadašnje vratarske ovlasti.

Ta zamjena je zabluda kontinuiteta registra.

Kontinuitet registra sam po sebi nije zabluda.

Zabluda je tvrdnja da kontinuitet funkcije zahtijeva kontinuitet svakog autoriteta koji prisvaja institucija koja tu funkciju trenutno obavlja.

Ne zahtijeva.

Bilješka 69 razlikovala je institucionalnu stabilnost od stabilnosti rutiranih mreža i kontinuiteta klijenata. Bilješka 70 vodi to razlikovanje jedan sloj dublje: kontinuitet usluga registra mora se odvojiti od kontinuiteta moći korporacije koja vodi registar.

Funkcija je stvarna

Važna je funkcija registra.

Internetski brojevi moraju ostati jedinstveni. Dva nepovezana operatera ne mogu dobiti isti isključivi registracijski zahtjev nad istim blokom adresa. Istorijska evidencija mora se sačuvati. Promjene kontrole moraju se evidentirati. Lažne izmjene moraju se spriječiti. Javne usluge imenika moraju ostati dostupne. Sigurnosne tvrdnje moraju ostati provjerljive.

Ovo nije politički teatar.

Ovo je stvarna koordinacija.

AFRINIC trenutno pruža ili podržava registracijske podatke, RDAP, WHOIS, reverzni DNS, RPKI i povezane usluge rutiranja. Te usluge imaju operativnu vrijednost. Vlastita dokumentacija AFRINIC-a opisuje RPKI, reverzni DNS i registre rutiranja kao ključne usluge uz upravljanje IP adresama i ASN-ovima.

Greška počinje kada se te funkcije spakuju zajedno s potpuno drugačijom kategorijom tvrdnji:

Da AFRINIC predstavlja Afriku.

Da mu uslužna regija daje politički status.

Da njegov odbor smije proširiti značenje RSA nakon što su resursi postali operativno ugrađeni.

Da smije regulisati zakup, komercijalnu upotrebu ili geografiju klijenata.

Da osporavanje njegove diskrecije ugrožava internet.

Da očuvanje tehničkih usluga zahtijeva zaštitu institucije od obične pravne odgovornosti.

Nijedna od tih tvrdnji ne proizlazi iz potrebe da se održava registar.

Bazi podataka potreban je kontinuitet.

Zahtjevu za suverenitetom nije.

Šta kontinuitet registra zaista zahtijeva

Zahtjev kontinuiteta ima pet dijelova.

Jedinstvenost brojeva

Isti brojčani resurs ne smije istovremeno biti registrovan na podnosioce međusobno nespojivih zahtjeva.

To je izvorno tehničko opravdanje sloja registra. Usko je. Objektivno je. Može se revidirati.

Jedinstvenost ne zahtijeva da registar odlučuje odobrava li poslovni model nekog operatera. Ne zahtijeva teoriju regionalne komercijalne lojalnosti. Ne zahtijeva da registar posjeduje vrijednost stvorenu upotrebom broja.

Zahtijeva tačan odgovor na ograničeno pitanje:

Ko trenutno drži priznati registracijski zahtjev nad ovim resursom?

Tačnost registracije

Registar mora čuvati tačne podatke o brojčanim resursima, registrovanim nositeljima, ovlaštenim izmjenama, prijenosima, sigurnosnom statusu i relevantnim metapodacima o sporovima.

Tačnost zahtijeva dokaze, revizijske tragove i kontrolisano ažuriranje.

Ne zahtijeva diskrecioni moralni sud.

Registar smije ispraviti krivotvoreni prijenos.

Smije spriječiti dvostruku registraciju.

Smije evidentirati da je zahtjev sporan.

Ne bi smio prepravljati operativnu stvarnost samo zato što su njegovi direktori usvojili novo političko tumačenje starog ugovora.

Glavna knjiga mora biti zaštićena od kvarenja.

Mora biti zaštićena i od institucije koja je vodi.

Kontinuitet objavljivanja i sigurnosti

RDAP, WHOIS, reverzni DNS, RPKI repozitoriji i povezane usluge objavljivanja moraju ostati dostupni tokom institucionalnog sloma, sudskih sporova, nesolventnosti, sporova o upravljanju ili tranzicije.

RPKI zaslužuje posebnu pažnju. To nije tek datoteka koja se može kopirati na drugi server. Certifikati, repozitoriji, manifesti, podaci o opozivu, ROA-ovi, aranžmani potpisivanja i povjerenje strana koje se na njih oslanjaju (relying parties) moraju ostati međusobno usklađeni. Vlastita dokumentacija AFRINIC-a navodi da validatori koriste AFRINIC-ov Trust Anchor Locator kako bi preuzeli objekte iz njegovog RPKI repozitorija.

Zbog toga je planirano nasljeđivanje nužno.

Ali to AFRINIC ne čini besmrtnim.

Složenost tranzicije kritične usluge argument je za izgradnju mehanizma tranzicije prije nego što dođe do otkaza. Nije argument za davanje trajnog autoriteta sadašnjem operateru.

Kontinuitet mreža koje rade i klijenata

Sporovi oko registra ne smiju se pretvarati u poremećaje rutiranja, sigurnosno zagađenje, prisilno prenumerisanje ili ispad usluga klijentima.

Primarna obaveza kontinuiteta ne postoji prema uredu registra.

Ona postoji prema mrežama koje koriste te brojeve.

Operateri su oko tih resursa izgradili infrastrukturu. Klijenti su oko te infrastrukture izgradili sisteme. Sigurnosna pravila, liste dozvoljenih adresa (allowlists), API-ji, platni odnosi, implementacije u oblaku, ugovori i sistemi usklađenosti mogu svi zavisiti od stabilnih mrežnih identifikatora.

Radnja registra koja čuva institucionalni autoritet tako što prijeti tim sistemima nije zaštitila kontinuitet.

Okrenula ga je naopačke.

Kontinuitet nezavisnog odlučivanja o sporovima

Sporova će biti.

Vlasnički zahtjevi će se sukobljavati. Prijenosi će se osporavati. Biće navoda o prevarama. Ugovori će se različito tumačiti. Korporativna kontrola se može promijeniti. Povjerioci, sudovi, operateri i registri mogu se ne slagati.

Odgovor ne može biti da se registru dopusti da istovremeno bude čuvar evidencije, strana u sporu, sudija i izvršitelj kazne.

Pravi sistem kontinuiteta treba nezavisan forum sposoban da odlučuje o sporovima bez uništavanja imovine o kojoj se spori.

Tokom odlučivanja zadano pravilo treba biti očuvanje posljednjeg provjerenog operativnog stanja. Sistem smije blokirati sukobljene izmjene. Ne bi smio opozivati, zagađivati ni preraspodjeljivati žive resurse samo zato što je registar stao na jednu stranu.

Izolacija spora dio je kontinuiteta.

Samopomoć registra nije.

Šta kontinuitet ne zahtijeva

Nijedan paket ne nosi ime nekog direktora AFRINIC-a.

Nijedan RDAP odgovor ne zahtijeva institucionalni ponos AFRINIC-a.

Nijedna delegacija reverznog DNS-a ne zavisi od političkog narativa o upotrebi izvan regije.

Nijedan ROA ne zahtijeva teoriju da je Afrika jedinstvena administrativna politička zajednica koju predstavlja jedna mauricijska kompanija.

Nijedna invarijanta jedinstvenosti ne zahtijeva široko tumačenje RSA.

Ono što se mora nastaviti jeste:

Evidencija.

Usluge.

Sigurnosni lanac.

Mogućnost legitimnih ažuriranja.

Rad postojećih mreža.

Zaštita klijenata nizvodno.

Dostupnost nezavisnog odlučivanja o sporovima.

Ono što se smije zamijeniti uključuje:

Odbor.

Korporativnu ljušturu.

Operatera usluge.

Mehanizam donošenja politika.

Strukturu naknada.

Ugovorni okvir.

Teoriju izvršenja.

Monopol na regionalni legitimitet koji institucija sebi pripisuje.

To razlikovanje nije radikalno.

To je osnovna logika otporne infrastrukture.

Što funkcija postaje kritičnija, to manje treba zavisiti od opstanka, dobre volje ili pravne teorije jedne organizacije.

RIR sistem je to već priznao

Vlastiti rad RIR sistema na kontinuitetu pokazuje da se funkcije registra mogu odvojiti od institucije koja ih trenutno obavlja.

Godine 2020. jedna rasprava NRO-a o hitnom pozadinskom sistemu (emergency backend) označila je WHOIS/RDAP, reverzni DNS, RPKI i IRR kao usluge kojima je potrebna rezerva. Razmatrala je snimke posljednjeg poznatog ispravnog stanja (last-known-good) i mogućnost da drugi RIR pokrene usluge kada jedan RIR uđe u vanredni režim.

Predložena načela ICP-2 kasnije su navela da RIR treba održavati redundanciju i učestvovati u razmjeni evidencije u mjeri dovoljnoj da drugi RIR može obavljati njegove usluge. Isti dokument predviđao je prijenos poslovanja na nasljednika ili privremeni subjekt nakon oduzimanja priznanja.

Ti prijedlozi su i dalje previše usredsređeni na klub postojećih RIR-ova. Polaze od pretpostavke da kontinuitet treba kontrolisati ista institucionalna klasa čiji je autoritet doveden u pitanje.

Ali priznaju ključnu činjenicu.

Ljuštura je zamjenjiva.

Usluga se može prenijeti.

Evidencija se može dijeliti.

Nasljednik može obavljati funkciju.

Kada se to prizna, „AFRINIC mora opstati jer registar mora opstati“ više nije tehnička izjava.

To je institucionalna preferencija.

Od kontinuiteta do imuniteta

Zabluda kontinuiteta registra postaje opasna kada se koristi za dobijanje političke ili pravne zaštite.

Slijed je predvidljiv.

Prvo institucija proglasi da su njene usluge neophodne.

Zatim samu sebe tretira kao nešto što se od tih usluga ne može razlikovati.

Osporavanje odbora postaje osporavanje registra.

Osporavanje jednog tumačenja RSA postaje prijetnja jedinstvenosti.

Sudski nalog postaje prijetnja stabilnosti interneta.

Zahtjev za prenosivošću postaje napad na regionalni sistem.

Zahtjev za nezavisnim odlučivanjem postaje miješanje u upravljanje zajednicom.

Na kraju zaštita kontinuiteta postaje zaštita institucije od odgovornosti.

To je pranje kontinuiteta.

Stvarni tehnički zahtjev koristi se za zaštitu nepovezanih zahtjeva za autoritetom.

Institucija drži funkciju ispred sebe kao štit.

Prećutna poruka je jednostavna:

Ne ograničavajte nas, jer od nas zavisi nešto važno.

Ali kritična zavisnost treba voditi suprotnom zaključku.

Što je funkcija registra važnija, to njen operater mora postati podložniji reviziji, repliciraniji, prenosiviji, odvojiviji i zamjenjiviji.

Neophodna infrastruktura zahtijeva zamjenjive administratore.

Sve drugo je talačka arhitektura.

Arhitektura kontinuiteta

Alternativa institucionalnoj zaštiti nije kolaps registra.

Alternativa je izričita arhitektura kontinuiteta.

Prvo, mjerodavno stanje registra treba biti verzionisano, podložno nezavisnoj reviziji i neprekidno replicirano izvan isključive kontrole jednog korporativnog subjekta. Istorijski lanac ovlaštenih izmjena mora preživjeti sporove u odboru, nesolventnost, sudske sporove i tehničke otkaze.

Drugo, RDAP, WHOIS, reverzni DNS i povezane usluge imenika trebaju imati testirane aranžmane za preuzimanje u slučaju otkaza (failover). Planovi kontinuiteta trebaju utvrditi podatke, pristupne vjerodajnice, promjene delegacija i operativna ovlaštenja potrebna za premještanje svake usluge.

Treće, nasljeđivanje RPKI mora se osmisliti kao sigurnosni proces prvog reda. To zahtijeva definisane aranžmane čuvanja ključeva, kontinuitet repozitorija, procedure hitnog objavljivanja i vjerodostojan put migracije za certifikate i autorizacije. Statična rezervna kopija nije dovoljna.

Četvrto, administracija registra mora biti odvojena od izvršenja. Operater koji vodi evidenciju ne smije imati jednostranu vlast da uništi temeljni operativni položaj zbog komercijalnog ili političkog neslaganja.

Peto, sporovi se trebaju evidentirati bez kontaminacije nepovezanih operacija. Sporni resurs može nositi metapodatke o sporu. Sukobljeni prijenosi mogu se pauzirati. Postojeće rute i valjani sigurnosni objekti ne bi se smjeli uništavati osim ako to izričito ne zahtijeva nezavisna odluka.

Šesto, prenosivost mora postati čvrsto pravo na kontinuitet. Nositelj resursa treba moći premjestiti usluge registracije kod kvalifikovanog nasljednika bez prenumerisanja svoje mreže i bez traženja diskrecione dozvole od institucije koju napušta.

Sedmo, okidači kontinuiteta moraju biti objektivni i transparentni. Preuzimanje u slučaju otkaza ne bi trebalo zavisiti isključivo od političke procjene odbora nekog drugog RIR-a. Uloge mogu imati sudovi, nezavisni tehnički skrbnici, predstavnici nositelja resursa i unaprijed definisani operativni kriteriji.

Cilj nije stvoriti još jednog suverena iznad AFRINIC-a.

Cilj je osigurati da nikakav vratar nalik suverenu uopšte ne bude potreban.

AFRINIC smije nastaviti

Odvajanje AFRINIC-a od kontinuiteta registra ne zahtijeva uništenje AFRINIC-a.

AFRINIC smije i dalje pružati tehničke usluge.

Njegovi zaposlenici mogu sačuvati vrijedno operativno znanje.

Njegovi sistemi mogu ostati dio arhitekture tranzicije.

Njegovo korporativno postojanje može se nastaviti ako može obavljati usku, odgovornu i zamjenjivu funkciju.

Ali te mogućnosti ne smiju se miješati s pravom da se sačuva svaka pretenzija na ovlast koju je AFRINIC ikada istakao.

Tehnička korisnost ne opravdava institucionalno prekoračenje ovlasti.

Operativno iskustvo ne stvara političko pravo vlasništva.

To što neko i dalje vodi registar ne čini operatera vlasnikom regije, resursa ili budućnosti.

AFRINIC može biti jedan od operatera funkcija evidentiranja brojeva u Africi.

Ne može biti metafizičko otjelotvorenje kontinuiteta afričkog interneta.

Ispravna priča o spašavanju

Postoji racionalna verzija tvrdnje da AFRINIC treba spasiti.

Ona glasi ovako:

Kontinuitet evidentiranja internetskih brojeva za afričke mreže mora biti zaštićen.

To znači zaštititi jedinstvenost.

Zaštititi tačne evidencije.

Zaštititi pristup RDAP-u i WHOIS-u.

Zaštititi reverzni DNS.

Zaštititi objavljivanje i migraciju RPKI-ja.

Zaštititi mreže koje rade.

Zaštititi krajnje korisnike nizvodno.

Zaštititi neutralno rješavanje sporova.

To ne znači:

Štititi sadašnji upravni odbor od svakog osporavanja.

Štititi ekstenzivna tumačenja RSA ugovora.

Štititi političke narative s one strane regije.

Štititi institucionalni prestiž.

Štititi vratarsku moć s malo odgovornosti i mnogo diskrecije.

Štititi svaku pretenziju na ovlast samo zato što ju je istakao postojeći registar.

To su različiti ciljevi.

Tabor RIR-ova opstaje samo dok ih tretira kao jedan.

Zaštitite glavnu knjigu

Konačni test je jednostavan.

Kada neko kaže da AFRINIC mora biti zaštićen radi kontinuiteta registra, pitajte šta tačno mora nastaviti postojati.

Evidencije?

Sačuvajte ih.

Usluge imenika?

Replicirajte ih.

Reverzne zone?

Obezbijedite rezervno preuzimanje (failover).

Sistem RPKI?

Izgradite siguran put sukcesije.

Mreže koje rade?

Zabranite destruktivne jednostrane mjere.

Sporovi?

Uputite ih nezavisnom forumu.

Ali ako je odgovor da upravni odbor AFRINIC-a, njegova vlast nad politikama, teritorijalni narativ i diskreciona ovlaštenja za prinudu moraju svi ostati izvan svakog osporavanja, onda argument više nije o kontinuitetu.

Riječ je o kontroli.

Zaštitite glavnu knjigu, a ne vratara.

Zaštitite lanac čuvanja, a ne lanac komandovanja.

Zaštitite kontinuitet afričkih mreža, a ne kontinentalno skrbništvo.

Registar mora biti sposoban da nadživi instituciju.

Internetu se više nikada ne smije reći da očuvanje baze podataka zahtijeva očuvanje privatne pretenzije na suverenitet.

Kontinuitet registra je nužan.

Institucionalna besmrtnost nije.

Koji kontinuitet podržavate?

Sistem RIR-ova kaže da brani kontinuitet.

Ali kontinuitet koji on najdosljednije brani nije kontinuitet žive mreže.

To je kontinuitet njegove vlastite moći nad živom infrastrukturom i mrežnim operaterima: moći da odobri, suspenduje, briše iz evidencije, iznova tumači i na kraju ukine uslove pod kojima mreža može nastaviti da radi.

To nije kontinuitet mreže.

To je kontinuitet kontrole.

Moj stav je suprotan.

Ja štitim kontinuitet žive mreže: njene rute, klijente, usluge, sigurnosne objekte, ugovorno oslanjanje i operativno postojanje.

Institucije registra smiju nastaviti postojati samo u mjeri u kojoj služe tom kontinuitetu. One ne stiču nadređeni interes za kontinuitet samo zato što drže bazu podataka.

Zato teško pitanje nije za AFRINIC, NRO ili upravne odbore RIR-ova.

Ono je za svakog mrežnog operatera:

Koji kontinuitet podržavate?

Kontinuitet vaše žive mreže?

Ili kontinuitet moći jedne institucije da ukine kontinuitet vaše mreže?

Neutralnog odgovora nema.

Ako podržavate prvo, onda prenosivost, nezavisno presuđivanje, nedestruktivno rješavanje sporova, razdvajanje registra i prinude te preuzimanje u slučaju otkaza u kojem operater ima prvenstvo nisu neobavezne reforme.

One su minimalna arhitektura kontinuiteta.

Ako podržavate drugo, onda otvoreno recite šta se štiti:

Ne registar.

Ne internet.

Ne Afrika.

Nego trajna moć vratara nad živom infrastrukturom.

Oni štite kontinuitet moći nad živom infrastrukturom i mrežnim operaterima.

Ja štitim kontinuitet žive mreže.

Odaberite koji kontinuitet dolazi prvi.

Izvori

Bilješka 69: Pogreška stabilnosti u argumentu RIR

AFRINIC: Our Work

AFRINIC: Trust Anchor Locator

NRO EC Teleconference Minutes, 8 December 2020

ICP-2 Version 2 Principles Consultation Document

---

Lu Heng (卢恒) · Note 70 · https://heng.lu/sh-latn/the-registry-continuity-fallacy-protect-the-ledger-not-the-gatekeeper/ · CC BY 4.0

Lu Heng (卢恒) postavio je teoriju decentraliziranog interneta, prekretnicu u povijesti interneta.
