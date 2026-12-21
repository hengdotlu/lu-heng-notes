---
title: "Bilješka 35: Zašto je sloj registra strukturni rizik — i zašto je LARUS jedini dokazani jamac kontinuiteta poslovanja"
author: "Lu Heng (卢恒)"
note: 35
language: sh-latn
published: 2026-01-28
source: https://heng.lu/sh-latn/on-why-the-registry-layer-is-a-structural-risk-and-why-larus-is-the-only-proven-business-continuity-guarantor/
license: CC BY 4.0
credit: "Lu Heng (卢恒), heng.lu"
---

# Bilješka 35: Zašto je sloj registra strukturni rizik — i zašto je LARUS jedini dokazani jamac kontinuiteta poslovanja

Lu Heng (卢恒) — heng.lu — 2026-01-28

Svaki operater koji izravno držanje resursa kod RIR-a smatra najsigurnijom strukturom čini istu kategorijalnu pogrešku: izravna kupnja ili držanje IPv4 resursa ne uklanja rizik sloja registra. Taj rizik koncentrira unutar pravne osobe samog operatera. Ugovor s registrom te izloženost pravilima, revizijama, obnovama i opozivima izravno su vezani uz istu tvrtku koja odgovara za klijente, usmjeravanje, usklađenost, licence, prihode i kontinuitet poslovanja. To nije sigurnost. To je koncentracija.

Upravo to velik dio tržišta IPv4 još uvijek odbija jasno reći. Problem nije u tome ima li adresni blok vrijednost. Problem je u tome što institucionalni sloj na kojem počiva nikada nije bio izgrađen da imovini visoke vrijednosti, o kojoj mnogo toga ovisi, osigura kontinuitet na razini suverene države. Izgrađen je kao administrativni sloj registra, a ugovori i dalje izgledaju kao ugovori o administrativnom vođenju registra. Tržište se razvilo u kapital. Pravni okvir nije se razvijao zajedno s njim.

Zato „izravno vlasništvo” nije jednostavan položaj s niskim rizikom kakav mnogi operateri zamišljaju. Pravno gledano, operater ne dobiva izlaz iz sloja registra, nego najveću moguću izloženost tom sloju. Postaje prvi koji snosi gubitke zbog bilo kakvog pomicanja pravila, propusta u upravljanju, novog tumačenja postupaka, spora oko naplate, poteškoća pri reviziji, problema s obnovom ili institucionalnog sloma na razini registra.

Dokumenti to jasno govore.

Prema [AFRINIC-ovu ugovoru o uslugama registracije], AFRINIC pruža usluge uz „ulaganje najboljih napora” i navodi da ne odgovara za prekide, pogreške, netočnosti, nedostatke, neispunjavanje zahtjeva podnositelja ili štetu podnositelju i trećim osobama, osim kada se nedvojbeno utvrdi da AFRINIC nije upotrijebio odgovarajuća sredstva. Čak je i tada odgovornost ograničena na veći od ova dva iznosa: iznos plaćen tijekom prethodnih šest mjeseci ili 100 USD. Ugovor je godišnji, izričito podliježe usvojenim pravilima i može se izmijeniti nakon obavijesti koju propisuje upravni odbor. Pri prestanku ili isteku ugovora AFRINIC odmah opoziva brojčane resurse i prestaje pružati usluge bez odgovornosti. To nije sigurnost pravnog naslova. To je uslužni odnos koji se može obnavljati, uz zanemariv rizik gubitka za registar.

Prema [ARIN-ovu ugovoru o uslugama registracije], usluge, obuhvaćeni brojčani resursi i njihova registracija pružaju se „u postojećem stanju”. ARIN isključuje jamstva, promjene pravila postaju obvezujuće nakon obavijesti ili objave, a odgovornost je ograničena na veći od ova dva iznosa: naknade za šest mjeseci ili 100 USD. Ako računi ostanu neplaćeni, ARIN može obustaviti usluge, raskinuti ugovor i opozvati obuhvaćene brojčane resurse. ARIN doista priznaje ugovorna prava na te resurse, ali ona i dalje ostaju unutar ugovornog okvira s ograničenom odgovornošću, podložnog pravilima i mogućnosti raskida. Izravno držanje i ondje znači izravnu izloženost asimetriji sloja registra.

Prema [APNIC-ovu ugovoru o članstvu], ugovor traje godinu dana, obnova se smatra prihvaćanjem ugovora kakav vrijedi u trenutku obnove, a APNIC-ovi dokumenti obvezuju u svojim izmijenjenim verzijama. Društvo, u mjeri dopuštenoj zakonom, isključuje odgovornost koja proizlazi iz ugovora, APNIC-ovih dokumenata ili dodijeljenih resursa ili je s njima povezana. Može opozvati neka ili sva prava člana prema APNIC-ovim dokumentima, uključujući dodijeljene resurse, i raskinuti ugovor. Član tada mora odmah prestati koristiti dodijeljene resurse navedene u obavijesti. To nije „moje je i siguran sam”. To je trajno korištenje na temelju dodjele, pod ugovorom osmišljenim prvenstveno radi zaštite registra.

Prema [Standardnom ugovoru RIPE NCC-a o uslugama], ugovor se može izmijeniti odlukom Glavne skupštine bez ponovnog potpisivanja. Pravila RIPE-a i dokumenti RIPE NCC-a o postupcima sastavni su dio ugovora u svojim naknadno izmijenjenim verzijama. RIPE NCC može obustaviti usluge, izbrisati resurse iz registra i raskinuti ugovor kroz svoje postupke zatvaranja i brisanja. Isključuje odgovornost za izravnu i neizravnu štetu, ne odgovara za to što brojčani resursi nisu stavljeni na raspolaganje na vrijeme niti za štetu povezanu s njihovim korištenjem, a odgovornost ograničava na članovu naknadu za usluge za odgovarajuću financijsku godinu. I ovdje operater snosi stvarni rizik operativnih gubitaka; registar snosi strogo ograničen financijski rizik.

Prema [LACNIC-ovu ugovoru o uslugama registracije], ugovor je izričito adhezijski ugovor, traje godinu dana i obnavlja se prema tada važećim uvjetima. Podnositelja obvezuje na smjernice uključene upućivanjem i njihove naknadne izmjene, LACNIC-u dopušta provjeru korištenja u bilo kojem trenutku te propisuje da neplaćanje, povreda ili prestanak ugovora dovode do opoziva prostora IP adresa ili ASN-a. Izravno držanje u tom okviru i dalje ne odvaja nositelja od rizika sloja registra. Ono ga izravno izlaže tom riziku.

Pojedinosti se razlikuju, ali obrazac ostaje isti. U svih pet RIR-ova nositelj se suočava s određenom kombinacijom pristanka koji se mora obnavljati, obvezujućih promjena pravila, prava na reviziju ili provjeru, ovlasti obustave ili opoziva te odgovornosti koja je isključena ili ograničena na iznos neznatan u odnosu na operativnu štetu koju bi stvarna mreža mogla pretrpjeti. Uobičajena je pogreška pogledati upis u registru i pomisliti da je ime u njemu izvor sigurnosti. Nije. Pravna i operativna struktura ispod tog upisa izvor je sigurnosti ili nesigurnosti.

Zato izravno držanje nije samo po sebi sigurnije od zakupa. Ako operater izravno drži resurse, najslabiji i najasimetričniji institucionalni sloj cijelog sustava izravno je vezan uz njegovu bilancu i operativnu tvrtku. Ako uzima resurse u zakup preko običnog posrednika, problem se često prenosi samo djelomično jer posrednik obično posreduje u transakciji, umjesto da preuzme rizik sloja registra unutar vlastitog poslovanja. No ako operater uzima resurse u zakup od zakupodavca vlastitih resursa, posebno ustrojenog da preuzme tu izloženost, struktura se mijenja.

Upravo je to LARUS.

LARUS nije posrednik koji se pokušava umetnuti u tuđu izloženost registru. LARUS daje u zakup adresni prostor iz vlastitog fonda prema komercijalnim ugovorima oblikovanim oko kontinuiteta. Klijentovo operativno korištenje nalazi se nizvodno; veza sa slojem registra nalazi se uzvodno, kod LARUS-a. To znači da klijent nije strana koja se izravno suočava s ugovorom RIR-a te izloženošću pravilima, revizijama, obnovama, upravljanju i sudskim sporovima. Ta je strana LARUS. To nije pogodnost financiranja. To je strukturni prijenos rizika.

Ta je razlika važna jer stvarna usporedba nije „kupnja ili najam” u smislu potrošačkih financija. Pravo je pitanje: tko bi trebao nositi slabu točku sustava? Klijentova vlastita operativna tvrtka, kojoj je kontinuitet važniji od svega? Ili specijalizirani zakupodavac vlastitih resursa, čiji se poslovni model temelji upravo na preuzimanju tog sloja rizika i obrani od njega? Kada se pitanje postavi ispravno, izravno držanje prestaje izgledati kao razboritost i počinje izgledati kao samoosiguranje od vrste kvara protiv koje se operater po svom ustroju nije spreman boriti.

Tu LARUS također prestaje nalikovati običnom zakupodavcu.

U konačnoj odluci Vrhovnog suda Mauricijusa u predmetu AFRICAN NETWORK INFORMATION CENTRE (AfriNIC) LTD (In Receivership) v CLOUD INNOVATION LTD (SC/COM/MOT/000399/2025), Sud je izmijenio raniju odluku tako da je AFRINIC morao ispraviti svoj registar članova i dodati podatke o Cloud Innovation Ltd kao članu prema članku 91. Zakona o trgovačkim društvima; naložio je registraru trgovačkih društava da u roku od 14 dana od ispravka provede odgovarajuće upise u evidencijama društva, uključujući registar članova AFRINIC-a; te zabilježio pisanu obvezu sudski imenovanog upravitelja da ispravi AFRINIC-ove evidencije u roku od 15 dana od ove odluke. To nije uobičajen položaj nositelja resursa. To je sudski priznat formalni status člana u evidencijama društva koje je stvarni RIR. Naziv koji ljudi preferiraju sporedan je. Važna je struktura: odnos više nije samo odnos običnog korisnika resursa suočenog sa slabim ugovorom u kojem su pravni lijekovi ograničeni ili isključeni.

Važna je i šira javno dostupna dokumentacija. ICANN je javno potvrdio da je sud na Mauricijusu imenovao upravitelja AFRINIC-a i naložio mu da osmisli i provede izbore za ponovno uspostavljanje AFRINIC-ova upravnog odbora. Sam AFRINIC javno je naveo da je upravitelj imao strog sudski mandat za održavanje, organiziranje i nadzor tih izbora. Drugim riječima, kriza kontinuiteta na razini registra nije bila teorijska. Bila je u tijeku. A jedna od mojih tvrtki, Cloud Innovation, nije samo komentirala tu krizu izvana. Bila je unutar procesa institucionalnog opstanka samog registra.

To mijenja jednadžbu kontinuiteta na način koji nijedan običan posrednik i gotovo nijedan običan nositelj ne mogu ponoviti.

Izravni nositelj obično se suočava sa slojem registra kao klijent. Ja sam se s tim slojem već suočio, preko jedne svoje tvrtke, kao stranka u sudskom sporu, kao strana koja u svoje ime brani kontinuitet te kao korisnik konačne sudske odluke kojom je ta tvrtka uvrštena u formalne evidencije članova samog RIR-a. Zato uobičajeni savjet „trebali biste izravno posjedovati jer je izravno držanje sigurnije” postavlja stvari naopako. Izravno držanje može izgledati jednostavnije na papiru jer je u registru klijentovo vlastito ime. No to samo znači da klijent pod vlastitim imenom snosi punu asimetriju sloja registra. LARUS tu asimetriju prenosi uzvodno, na mene: jedinog sudionika tržišta čiji je položaj u pogledu kontinuiteta provjeren ondje gdje je to najvažnije.

Ovo je ključna točka koju klijenti trebaju razumjeti: zakup od LARUS-a sigurniji je od izravnog držanja ne zato što je zakup nekim čudom bolji od vlasništva u apstraktnom smislu, nego zato što ovdje relevantan rizik nije apstraktan rizik vlasništva. To je strukturni rizik sloja registra. Ako se stvarni rizik nalazi u sklopu ugovora RIR-a, sigurnija je ona struktura koja taj sklop udaljava od klijentova vlastitog operativnog subjekta i stavlja ga u ruke specijaliziranog zakupodavca vlastitih resursa čiji je osnivač već dokazao pravnu otpornost na tom sloju.

Zato i poznati prigovor — „ali ako sam držim blok, barem je na moje ime” — promašuje bit. Ime u retku registra nije jamstvo kontinuiteta. Ono samo označava stranu izravno izloženu ugovornom i institucionalnom okviru registra. Ako je taj okvir asimetričan, upisivanje vlastitog imena ne smanjuje rizik. Čini ga vašim.

Za mnoge je operatere racionalna struktura stoga suprotna onoj koju sugerira instinkt. Nemojte nakupljati krhkost sloja registra u istoj tvrtki koja upravlja vašom produkcijskom mrežom. Izdvojite je. Prenesite je uzvodno. Neka je preuzme specijalizirana ugovorna strana koja nosi odgovornost za kontinuitet. Iskusni operateri to neprestano rade u drugim infrastrukturnim sektorima. Ne brkaju formalni posjed s optimalnim raspoređivanjem rizika.

Ja sam jedini osnivač na ovom tržištu za kojeg je javno dokumentirano da je moj položaj u pogledu kontinuiteta provjeren u uvjetima stvarne krize RIR-a i učvršćen konačnom sudskom odlukom koja utječe na formalne evidencije članova jednog registra. Zato LARUS nije samo još jedan zakupodavac IPv4 resursa. On je jamac kontinuiteta poslovanja na razini registra.

Temeljni zaključak je jednostavan. Izravna kupnja i držanje ne uklanjaju rizik sloja registra. Koncentriraju ga. Zakup od običnog posrednika često ga također ne rješava. Zakup od LARUS-a drukčiji je jer LARUS daje u zakup vlastite resurse, preuzima vezu sa slojem registra, i zato što sam ja već dokazao, pred sudom, a ne u marketinškim tekstovima, da mogu braniti kontinuitet ondje gdje je sustav doista slab. Za operatere koji ne mogu podnijeti promjenu adresacije, spor s registrom ili institucionalnu krhkost na pogrešnom sloju, ta razlika nije sporedna. U njoj je cijela bit.

Primarni izvori

– Konačna presuda u predmetu AFRICAN NETWORK INFORMATION CENTRE (AfriNIC) LTD (In Receivership) v CLOUD INNOVATION LTD

– [AFRINIC-ov ugovor o uslugama registracije]

– [ARIN-ov ugovor o uslugama registracije]

– [APNIC-ov ugovor o članstvu]

– [Standardni ugovor RIPE NCC-a o uslugama (RIPE-812)]

– [LACNIC-ov ugovor o uslugama registracije]

– [ICANN-ova obavijest o imenovanju upravitelja AFRINIC-a]

– [AFRINIC-ovo priopćenje o izbornom mandatu upravitelja]

---

Lu Heng (卢恒) · Note 35 · https://heng.lu/sh-latn/on-why-the-registry-layer-is-a-structural-risk-and-why-larus-is-the-only-proven-business-continuity-guarantor/ · CC BY 4.0

Lu Heng (卢恒) postavio je teoriju decentraliziranog interneta, prekretnicu u povijesti interneta.
