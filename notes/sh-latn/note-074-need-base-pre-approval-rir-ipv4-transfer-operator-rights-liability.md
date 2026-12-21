---
title: "Bilješka 74: Procjena na temelju potreba i prethodno odobrenje — veto RIR-a na prijenose IPv4"
author: "Lu Heng (卢恒)"
note: 74
language: sh-latn
published: 2026-09-18
source: https://heng.lu/sh-latn/need-base-pre-approval-rir-ipv4-transfer-operator-rights-liability/
license: CC BY 4.0
credit: "Lu Heng (卢恒), heng.lu"
---

# Bilješka 74: Procjena na temelju potreba i prethodno odobrenje — veto RIR-a na prijenose IPv4

Lu Heng (卢恒) — heng.lu — 2026-09-18

Zašto ISP-ovi i telekom operateri ne bi trebali imati dopuštenje svog zapisničara za ulaganje

Davatelj internetskih usluga (ISP) ne angažira registar da postane njegov investicijski odbor.

Razmislite o tome da operater širi svoju mrežu. Njegovi inženjeri dizajnirali su implementaciju. Njegov financijski tim sredio je novac. Prodavatelj je spreman prenijeti IPv4 resurse. Strane su identificirale blok, potvrdile jedna drugu i dogovorile komercijalne uvjete.

Tada registar od operatera traži opravdanje svoje poslovne potrebe.

Ovdje se govori o ovom problemu: "procjena temeljena na potrebama” ili procjena prijenosa IPv4 temeljena na potrebama, te procesi prije odobrenja izgrađeni oko toga. Predmet nije ovjera prijenosa. Zahtjev je da kupac zadovolji procjenu regionalnog internetskog registra (RIR) o tome koliko adresnog prostora treba nabaviti i kada ga treba koristiti.

Za operatera, pitanje dolazi prije bilo kakvog pitanja brzine obrade ili naknade: gdje je zapisničar stekao pravo na donošenje te investicijske odluke?

Moj odgovor, pod Running-Code Primacy, jest da funkcija registra ne daje takvo pravo. Tehnička provjera i komercijalna dozvola različite su funkcije. Postojanje prvog ne utvrđuje legitimitet drugog. To je granica razvijena u bilješkama 64 i 65 i navedena u članku VI bilješke 72, Zakon o pravima jedinstvenosti koordinacije.[1]

Test prvih principa: promijenite prognozu, održite mrežu konstantnom

Započnite sa stvarnim problemom koordinacije, a ne preferiranim opisom same institucije.

Zapisi brojčanih resursa trebaju razlikovati ovlaštene promjene od krivotvorenih uputa i nekompatibilnih zahtjeva. Sudionici trebaju pouzdane dokaze o kontroli, povijest koja se može revidirati i koherentne sigurnosne informacije. Ti se zahtjevi tiču ​​može li se vjerovati promjeni.

Sada usporedite dva predložena transfera. Prefiks je identičan. Stranke i njihova ovlast su identični. Instrument prijenosa je autentičan. Ne postoji proturječna tvrdnja. Predloženo usmjeravanje i sigurnosni prijelaz su identični.

Samo se predviđanje kupca mijenja: raspoređivanje unutar osamnaest mjeseci u jednom slučaju, raspoređivanje preko trideset šest mjeseci u drugom slučaju.

Što se promijenilo u problemu jedinstvenosti?

Ništa.

Procjena potreba može dati drugačiji rezultat komercijalne prihvatljivosti. Ali dokazi koji potvrđuju promjenu kontrole nisu postali slabiji. Drugi nositelj se nije pojavio. Nijedan krivotvoreni potpis nije postao pravi. Nijedan nedostatak sigurnosti usmjeravanja nije izliječen skraćivanjem poslovne prognoze.

Kada pravilo mijenja komercijalnu prihvatljivost bez promjene relevantnih tehničkih uvjeta, njegovo opravdanje ne može biti jednostavno "jedinstvenost".

Time se povijest ne briše. RFC 7020 opisuje upravljanje konačnim skupom podataka, hijerarhijsku dodjelu i registraciju kao različite funkcije sustava registra internetskih brojeva. Operativne potrebe bile su dio tog okvira raspodjele.[2] Pitanje je utvrđuje li ta povijest kontinuirano pravo na presuđivanje kupnje resursa koje već posjeduje netko drugi. To pravo ne utvrđuje samo ponavljanjem.

Pravilo za distribuciju nedodijeljenog skupa je pravilo za odlučivanje o tome kako se taj skup izdaje. Prijenos na sekundarno tržište drugačiji je događaj. Registar ne isporučuje naknadu prodavatelja niti financira ulaganje kupca. Primjena testa razdoblja dodjele na njega zahtijeva zasebno obrazloženje.

Moje je načelo uže od tvrdnje da je svaka tržišna transakcija mudra: komercijalna prosudba ne spada u obvezni koordinacijski sloj osim ako izbor stvarno prijeti zajedničkoj tehničkoj invarijanti.[1]

Prijevara zahtijeva kontrolu dokaza. Suprotstavljeni zahtjevi zahtijevaju rješenje. Obvezujuća zakonska ograničenja zahtijevaju pridržavanje onih koji su im podvrgnuti. Nijedno od toga ne stvara opći mandat registra za odlučivanje je li ISP-ov plan proširenja dovoljno uvjerljiv.

Što znači “procjena na temelju potreba” u objavljenim pravilima

Razlike između registara su važne. “Potrebna baza” nije jedno identično pravilo koje se primjenjuje posvuda.

APNIC čini razliku eksplicitnom u odjeljku 11.1.3 svojih Pravila o resursima internetskih brojeva, APNIC-127, verzija 015, od 20. veljače 2025. Primatelji prijenosa moraju pokazati detaljan plan za korištenje resursa u roku od dvadeset i četiri mjeseca. Postojeći nositelji također moraju pokazati prošlu upotrebu i usklađenost u vezi s ranijim delegiranjem. Odjeljak 11.2.3 primjenjuje te uvjete primatelja na dolazne prijenose između RIR.[3]

ARIN odvaja minimalni početni prijenos od većih akvizicija. Njegov Priručnik o politici brojčanih resursa, odjeljak 8.5.5, pruža put do većeg početnog ili dodatnog bloka kroz dokumentaciju o najmanje 50% korištenja unutar dvadeset i četiri mjeseca. Odjeljak 8.5.6 zahtijeva najmanje 50% učinkovitog korištenja kumulativne imovine za organizacije s dodjelom ARIN-a koje traže dodatne adrese. Druge odredbe nude posebne alternative i iznimke. To nisu samo provjere da je prodavatelj odobrio prijenos.[4]

RIPE NCC-a Politike prijenosa resursa iz listopada 2023. ne nameću opću demonstraciju budućih potreba za uobičajene prijenose unutar regije. Odjeljak 3.2 zasebno zahtijeva plan korištenja najmanje 50% u roku od pet godina za dolazne prijenose iz regija koje zahtijevaju da regija primateljica održava politike temeljene na potrebama. Ostala ograničenja prijenosa ostaju; nepostojanje testa općih potreba nije nepostojanje pravila.[5]

Ova varijacija ne dokazuje da je svako ograničenje nezakonito. To dokazuje nešto temeljnije za tehnički argument: ispitivanje općih potreba nije neodvojivo od održavanja funkcionalnog registra prijenosa.

Test potreba također može proći kroz uvjete kompatibilnosti među registrima. To je uvjet povezan s institucionalnom suradnjom, a ne dokaz da je predviđanje kupca dio tehničkog identiteta adrese.

Operaterima je razlika važna jer naši planovi implementacije ne postaju više ili manje autentični kada izvor bloka promijeni registar.

Povijesni zapis već sadrži prigovor

Ovaj argument nije započeo ovom bilješkom.

Na APNIC 31 2011., Geoff Huston, izričito govoreći kao pojedinac, upozorio je da bi umjetne prepreke za unos u registar mogle gurnuti transakcije izvan registra i oštetiti njegovu točnost. U istom transkriptu, Nigel Titley je objasnio da su uvjeti temeljeni na potrebama zadržani u ranijoj politici prijenosa RIPE-a kako bi se osiguralo njezino prihvaćanje: "Bio je to ustupak." [6]

To je dokaz osporavanog institucionalnog izbora, a ne bezvremenskog inženjerskog zahtjeva.

U rujnu 2017. APNIC raspravljao je o proporciji 118, koja je predložila uklanjanje procjene potreba za prijenose, podložno iznimci između RIR. Sažetak Tajništva zabilježio je argumente o vođenju evidencije, razlikovanju od besplatne distribucije i otkrivanju osjetljivih poslovnih informacija. Također je zabilježio suprotna pitanja: špekulacije, gomilanje, zlouporabu i prijevaru. Prijedlog nije postigao konsenzus na tom sastanku i naposljetku je odbačen u veljači 2019..[7][8]

U sažetku je također zabilježena obrana da je samo jedan transfer odbijen zbog nepokazivanja potrebe u prethodnih dvanaest mjeseci.[8]

Nizak broj odbijanja ne mjeri trošak procesa. Ne otkriva vrijeme koje su potrošili uspješni podnositelji zahtjeva, preuređene obveze, smanjen broj prijava ili transakcije koje nikada nisu pokušane.

Ni zabrinutost oko lažnih prijenosa ne odgovara na razliku između provjere autentičnosti uputa prodavatelja i procjene kupčeve prognoze potražnje. Predloženu kontrolu treba ispitati u odnosu na određeni kvar za koji tvrdi da sprječava.

Povijesno pitanje stoga nije je li itko primijetio granicu. Zapisnik pokazuje da sudionici jesu. Neriješeno je pitanje zašto je pregled komercijalne potražnje ostao uvjet evidentiranja transfera.

Operater kupuje spremnost, a ne samo trenutnu iskorištenost

Prozor predviđanja registra i horizont ulaganja operatera nisu ista stvar.

Razmislite o regionalnom ISP-u koji se priprema poslužiti novom poslovnom korisniku. Klijent želi dokaz da će kapacitet biti dostupan prije nego što se posveti migraciji. ISP želi steći resurse prije nego što obeća isporuku. Procjena potreba koja inzistira na snažnijim dokazima o predanoj potražnji može staviti input iza obveze koju je input potrebno osigurati.

Ovo nije dokaz da se svaka aplikacija susreće s tim problemom. Identificira put neuspjeha: zahtijevajući dovršeni posao kao dokaz za stjecanje inputa potrebnog za njegovu izgradnju.

Ista logika vrijedi za rezervni kapacitet, postupno širenje mreže i akvizicije kako bi se izbjegla ponovljena nabava. Neiskorišteni kapacitet danas može imati vrijednost opcije sutra. Njegov trošak nosivosti daje operateru razlog da ga ne nabavi slučajno. Prag korištenja registra ne može sam po sebi odrediti je li ta opcija vrijedna svoje cijene.

Komercijalni nedostatak ostaje kod operatera. Ako je prognoza pogrešna, operater drži višak zaliha. Ako je ispravno, ali akvizicija kasni, operater može izgubiti kupca. Registar ne zauzima niti jednu stranu te investicijske pozicije.

Ovo je poanta Lokalne buduće odluke: ovi komercijalni izbori trebaju ostati izvan zajedničkih pravila validacije, a ne vraćati se operateru tek nakon središnjeg odobrenja.[1]

Spremnost na plaćanje nije potpuni test društvene koristi. To je dokaz da je identificirana strana spremna uložiti kapital. Tvrdnja o gomilanju također nije potpuni test štete. Tamo gdje postoji stvarna prijevara, tržišna manipulacija ili antikonkurentsko ponašanje, treba ispitati relevantne činjenice i pravne standarde. Kupnja prije postavljanja nije, sama po sebi, dokaz nijednog od njih.

Postoji i strana prodavača. Operater koji prodaje višak adresa možda pretvara neiskorištene kapacitete u financiranje za vlakna, tranzit ili opremu. Blokiranje kupca stoga može odgoditi kapitalne odluke dvaju poduzeća odjednom.

Prodavatelj također može biti član registra. Institucija ne može dokazati da štiti članove samo ograničavanjem onoga što jedan član može kupovati od drugog.

Prethodno odobrenje ne daje odgovor na pitanje autoriteta

Prethodno odobrenje pomiče procjenu ranije. Ne utvrđuje zašto procjena tu pripada.

APNIC nudi primateljima mogućnost procjene njihovih potreba prije lociranja prodavatelja. Njegov vodič navodi da odobrenje traje dvadeset i četiri mjeseca i da prijenos unutar odobrene veličine ne zahtijeva od primatelja da ponovno dostavi obrazloženje.[9]

ARIN također nudi prethodno odobrenje na temelju projicirane potrebe za dvadeset četiri mjeseca i kaže da kvalificirani zahtjevi za prijenos podneseni unutar tog razdoblja neće biti predmet ponovne provjere procjene potreba.[10]

To su korisne obveze unutar postojećeg procesa. Operater ih treba sačuvati prilikom sklapanja komercijalnih aranžmana. Kasniji spor oko ponovnog otvaranja već riješenog pitanja razlikuje se od šireg prigovora na obveznu reviziju potreba.

Ali čak i savršeno ispoštovano prethodno odobrenje ostavlja temeljno pitanje netaknutim: zašto bi operaterov plan akvizicije zahtijevao komercijalnu suglasnost zapisničara?

Također postoji razlika između roka za odgovor i roka za dovršenje. ARIN-ova stranica za prethodno odobrenje obećava odgovore u roku od dva radna dana, uključujući naknadne cikluse pitanja i odgovora; to nije obećanje da ćete završiti cijelu procjenu unutar dva dana.[10]

Proces može ispuniti svaki cilj odgovora dok mu je potrebno mnogo više vremena za rješavanje. Je li određeno trajanje opravdano ovisi o stvarnim zahtjevima i dokazima. Operater ne može procijeniti rizik izvršenja samo na temelju brzine odgovora.

Brže dopuštenje nije isti proizvod kao oslobađanje od nepotrebnog zahtjeva za dopuštenjem.

Članstvo ne čini registar glavnim članom

Član RIR ima nekoliko odvojenih odnosa: sa svojim kupcima, dobavljačima, investitorima i registrom. Njihovo sažimanje u “zajednicu” zamagljuje tko se što obvezao i tko snosi koji gubitak.

Tehnički zaposlenik može biti ovlašten za vođenje evidencije registra, a da nije ovlašten delegirati strategiju nabave tvrtke. Opseg bilo koje ovlasti mora se utvrditi iz stvarnog imenovanja ili sporazuma. Sudjelovanje u raspravi nije zamjena za taj upit.

Jednako tako, članstvo ne znači da svaki drugi član ima pravo odobriti ulaganje operatera. Komercijalni konkurenti mogu dijeliti tehnički referentni sustav bez dijeljenja investicijskog odbora.

Praktični izvor utjecaja registra je zamjena. Može li operater dobiti isto priznato ažuriranje od drugog pružatelja uz očuvanje resursa i njegovog kontinuiteta? Ili mora odustati od transakcije, zamijeniti resurse ili prihvatiti drugu radnu poziciju?

Kupnja drugog sredstva nije isto što i zamjena upravitelja sredstva za koje je već ugovoren.

Ta je razlika ključna za argument o prenosivosti u bilješci 67: prenosivost na razini resursa odnosi se na evidenciju i dokaz kontrole, a ne samo na premještanje članstva ili pravne adrese tvrtke.[11]

Mala institucija može kontrolirati važnu ovisnost. Tržišna moć procjenjuje se kroz ograničenja konkurencije i alternative, a ne kroz broj zaposlenih. Australsko povjerenstvo za tržišno natjecanje i zaštitu potrošača izričito identificira prepreke ulasku i slobodu od ograničenja kupaca ili konkurenata kao relevantna razmatranja.[12]

Sposobnost zadržavanja ažuriranja uspostavlja praktičnu prednost. On, sam po sebi, ne uspostavlja zakonsko pravo na svaki uvjet nametnut kroz tu polugu.

Pravna izloženost: osporite i ponašanje i pravilo

Princip odgovornosti je jasan: institucija koja nezakonito ometa trgovinu mora odgovarati za nadoknadivi ekonomski gubitak koji uzrokuje njeno ponašanje. Australsko zakonodavstvo o tržišnom natjecanju izričito predviđa način naknade štete za gubitke uzrokovane kršenjem njegovih odredbi o tržišnom natjecanju.[13]

Za tužbu je još uvijek potreban razlog za pokretanje postupka, nadležnost, uzročna veza i dokazi. Arhitektonski argument protiv odobrenja temeljenog na potrebama nije zamjena za te elemente. Identificira što bi trebalo izazvati; zakon određuje raspoloživi pravni lijek.

Postoje dva različita spora. Jedan se odnosi na ponašanje koje odstupa od važećeg ugovora ili obveze. Drugi se odnosi na ograničenje koje samo po sebi može biti nezakonito čak i kada ga osoblje primjenjuje točno onako kako je napisano.

Ugovorne obveze i pouzdanje

Objavljeni ugovor o članstvu APNIC-a zahtijeva pružanje prava i usluga u skladu sa svojim rasporedom članstva i drugim APNIC dokumentima. Sporazum također odabire pravo Queenslanda i sudove, ovisno o dokumentu o rješavanju sporova.[14]

Članov pravni dosje stoga treba identificirati stvarni potpisani ugovor, ugrađene dokumente i posebno odobrenje. Je li registar zahtijevao nešto što ti instrumenti ne zahtijevaju? Je li ponovno otvorio procjenu koja je primjenjiva obveza podmirena? Je li propustio ispuniti dospjelu obvezu?

To su pitanja ugovorne konstrukcije i izvedbe, a ne samo pitanje je li podnositelj zahtjeva ostao pristojan u tiketu podrške.

Ugovorne štete obično uspoređuju stvarni položaj tužitelja s položajem koji bi proizvela pravilna izvedba, podložno primjenjivim ograničenjima, uključujući udaljenost i ublažavanje. One nisu automatski ograničene na cijenu administrativne usluge.[15]

Oslanjanje na postojeći poduhvat za ublažavanje izloženosti ne znači da je odobrenje temeljeno na potrebama opravdano kao trajna arhitektura. Operateri mogu provoditi današnje obveze dok osporavaju dizajn koji ih je učinio nužnima.

Tržišna moć i šteta konkurenciji

Odjeljak 46 australskog Zakona o tržišnom natjecanju i potrošačima iz 2010. zabranjuje ponašanje korporacije sa značajnom tržišnom snagom ako ima svrhu, učinak ili vjerojatni učinak značajnog smanjenja tržišnog natjecanja na tržištu obuhvaćenom odjeljkom.[16]

U upitu se mora identificirati mjerodavno tržište i njegova povezanost s uslugama registra. Mora ispitati zamjene, ulazne barijere i konkurentske posljedice ograničenja. Sama neugodnost operatera ne dokazuje kršenje zakona o tržišnom natjecanju. ACCC jasno pravi razliku: posjedovanje tržišne moći samo po sebi nije protuzakonito, a odbijanje trgovanja nije automatski zabranjeno.[12]

Ozbiljna tvrdnja bi postavila pitanje sprječavaju li sporni uvjeti inače sposobne operatere da uđu ili se prošire, isključuju li konkurentski model opskrbe ili ograničavaju mobilnost resursa na način koji materijalno narušava konkurenciju. Ovo su hipoteze koje treba testirati kroz transakcije, dokaze kupaca i analizu tržišta - a ne nalazi utvrđeni ovim esejem.

Relevantna usporedba nije "nema koordinacije". To je koordinacija s provjerenom kontrolom i točnim zapisima, ali bez izazovnih ograničenja komercijalnih potreba. Ta usporedba testira doprinosi li dodatno ograničenje nečemu što je potrebno ili jednostavno ograničava sudjelovanje.

Ako se utvrdi zakonska povreda i gubitak, odjeljak 82 dopušta postupak naknade štete. Odjeljak 80 pruža mehanizam zabrane za relevantne prekršaje.[13] Član ne mora tretirati internu raspravu o politici kao jedino zamislivo mjesto za osporavanje komercijalnih ograničenja.

Klauzula o isključenju je drugo pitanje, a ne odgovor

Ugovor APNIC traži široko isključenje odgovornosti, u mjeri dopuštenoj zakonom i podložno određenim iznimkama. Istodobno zahtijeva od članova da ga obeštete za gubitke koji proizlaze iz njihovih kršenja.[14]

Formulacija utvrđuje raspodjelu rizika koju institucija traži. Ostaje da se testira njegova provedivost i primjena na određenu tražbinu.

Za prihvatljive australske standardne ugovore za male tvrtke, režim nepoštenih ugovornih uvjeta posebno je relevantan. Okvir nakon studenog 2023. uključuje tvrtke s manje od 100 zaposlenika ili godišnji promet ispod 10 milijuna australskih dolara, ovisno o ugovoru i zahtjevima za početak. Ispituje značajnu neravnotežu, nužnost zaštite legitimnih interesa i štetu. Sud razmatra ugovor u cjelini; neprivlačan pojam nije automatski nevaljan.[17]

Operater bi trebao ispitati navodni komercijalni veto zajedno s navedenom sposobnošću promjene uvjeta, dostupnim izlazom i ograničenjem pravnog lijeka. Njihov zajednički učinak važniji je od bilo koje klauzule koja se čita zasebno.

Obrana ne može završiti na "potpisali ste". Jednako tako, tvrdnja ne može završiti na "nismo imali alternative". Oba se moraju ispitati u odnosu na stvarni ugovor i primjenjivi zakon.

Privatne tehničke ustanove već su se suočavale s odgovornošću

Šira tvrdnja da tehnička stručnost ili neprofitni status uklanja komercijalno ponašanje iz pravnog nadzora već je ispitana drugdje.

u Američko društvo inženjera strojarstva protiv Hydrolevel Corp., 456 U.S. 556 (1982.), Vrhovni sud Sjedinjenih Američkih Država proglasio je neprofitnu organizaciju za standarde građansko odgovornom prema antimonopolskom zakonu za kršenja antimonopolnog prava od strane njezinih agenata počinjena s očiglednim ovlaštenjem. Tehničko tumačenje korišteno je protiv konkurentskog proizvoda.[18]

u Saveznička cijev & Conduit Corp. protiv Indian Head, Inc., 486 U.S. 492 (1988.), Sud je odbacio Noerrov antimonopolski imunitet zbog proizvođačeve manipulacije postupkom privatnih standarda. Utjecaj udruge i usvajanje njezina kodeksa od strane javnih tijela nisu osporavano privatno ponašanje pretvorili u zaštićenu državnu akciju.[19]

Nijedna prosudba ne određuje valjanost testa potreba RIR. Oni utvrđuju da privatni standardistički strojevi nisu opća pravna sigurna luka. Operaterov slučaj mora dokazati relevantno ponašanje, a ne posuđivati ​​ishod nekog drugog spora.

Nepostojanje uspješnog osporavanja određene registarske prakse ne može se smatrati presudom koja je potvrđuje. Neizvršenje je okolnost, a ne imunitet.

Gubitak pripada dosjeu s dokazima

Kašnjenje registra treba analizirati kroz kritični put operatera.

Pretpostavimo da je operater izdvojio 2 milijuna USD posuđenih sredstava koja se ne mogu vratiti ili rasporediti tijekom dodatnog čekanja od šezdeset dana. Uz pretpostavljenu godišnju stopu financiranja od 10%, jednostavna kamata tijekom tog razdoblja iznosi približno 32 877 američkih dolara. Ovo je ilustracija, a ne promatrani prijenosni gubitak ili trenutna kotacija financiranja.

Pravnom tužbom bi se utvrdilo je li novac stvarno vezan, kolike su kamate nastale i je li osporeno ponašanje uzrokovalo dodatni rok. Kapital koji je ostao slobodno dostupan ne može se smatrati zarobljenim samo da bi se povećala tražbina.

Ista se disciplina odnosi na troškove zamjenske adrese, odgođenu implementaciju i izgubljeno poslovanje s klijentima. Izgubljeni prihod nije automatski izgubljena dobit. Kupoprodajna cijena nije automatski gubitak ako kupac zadrži svoj novac. Treba uzeti u obzir izbjegnute troškove i uspješno ublažavanje.[15]

Odlučujući zapis povezuje četiri stvari: zahtjeve i dokaze; postupanje registra i navedeni razlog; transakcija koja bi inače bila obavljena; i inkrementalne financijske posljedice.

Sačuvajte verzije pravila i odobrenja na koja se oslanjate. Odvojite vrijeme potrošeno na dobivanje nedostajućih dokaza o autentičnosti od vremena utrošenog na odgovaranje na pitanja o komercijalnim potrebama. Utvrdite kada su prodavatelj, financiranje i implementacija nizvodno bili spremni. Zabilježite nezavisne prepreke jednako pažljivo kao i one stvorene u registru.

Za tvrdnju o tržišnom natjecanju dodajte dokaze o učincima izvan jedne bilance: je li izbor korisnika, ulazak ili širenje bili narušeni. Za ugovorno potraživanje, identificirajte određenu obvezu koja je prekršena. Potraživanja se mogu činjenično preklapati, a da ne postanu pravno zamjenjiva.

Ono što je najvažnije, nemojte zamijeniti eventualno odobrenje s izostankom gubitka. Financijski trošak koji je već plaćen ili stvarno izgubljena komercijalna prilika ne nestaju kada se ulaznica zatvori.

Iznos se mora dokazati. Ne treba se pretpostaviti da je institucija izuzeta od odgovora na njega.

Odgovornost ne kupuje pravo na vladanje

Postoji zamka u zaustavljanju na kompenzaciji.

Registar bi mogao prihvatiti veću odgovornost uz zadržavanje istog nepotrebnog komercijalnog veta. To bi koštalo neke posljedice. To ne bi izliječilo problem autoriteta.

Moje stajalište nije da RIRs može odobriti naše poslovne planove nakon što imaju dovoljno osiguranja. Radi se o tome da odobravanje poslovnog plana ne spada u zajedničku funkciju koordinacije. Odgovornost se odnosi na već prouzročenu štetu; arhitektura se odnosi na uklanjanje mehanizma koji ga može ponovno uzrokovati.

Tri principa ostaju ograničenja dizajna. Minimalna početna specifikacija ograničava uobičajena pravila na provjerljive zahtjeve jedinstvenosti, kontrole, sigurnosti i interoperabilnosti. Lokalizirana buduća odluka ostavlja ulaganja, vrijeme postavljanja i komercijalne dogovore izvan tih zajedničkih pravila. Dobrovoljno posvojenje sprječava da kasnije institucionalne preferencije postanu obvezne samo putem objave.[1]

Dugoročni cilj je neovisno provjerljivo, prenosivo stanje - a ne zamjenski odbor koji provodi isti test potreba. Redovna valjanost ne bi trebala zahtijevati mišljenje stalne institucije o komercijalnom planu operatora.

Taj cilj nosi inženjerske obveze. Autentifikacija, proturječne povijesti, ugroženi ključevi, ponavljanje, sigurno nasljeđivanje i granice kompatibilnosti moraju se riješiti. Napomena 64 izričito prepoznaje rizike sigurnosti i fragmentacije; ne obećava da decentralizacija uklanja svaki način kvara.[1]

Tijekom prijelaza, postojeći registri mogu nastaviti održavati korisne zapise i usluge objavljivanja. Te bi funkcije trebale ostati odvojene od trgovačkog sudovanja. Sama replikacija baze podataka nije dovoljna za RPKI sukcesiju: ​​potpisivanje, certifikat i kontinuitet pouzdajuće strane također zahtijevaju operativni prijelaz. Ta je razlika razvijena u bilješci 70.[20]

Cilj nije ukloniti dokaze. To je uklanjanje nepotrebne diskrecije zapisničara nad onim što dokazi smiju opisati.

Zaključak operatera

Za ISP-a, telekomunikacijskog operatera ili drugog mrežnog operatera, problem nije može li odjel za odobravanje na temelju potreba postati ugodniji. Treba li dobavljač koordinacije uopće zauzeti točku odlučivanja.

Mi snosimo troškove akvizicije, neiskorištenog kapaciteta, implementacije i dostave kupcima. Posao registra nije da svoju prognozu zamijeni našom. Njegova korisna uloga je učiniti kontrolu čitljivom i prijenose pouzdanima bez da postane komercijalni principal.

Baza potreba nije dokaz kontrole. Prethodno odobrenje nije izvor prava operatera na ulaganje. Članstvo nije delegiranje poslova člana na zapisničara.

Tamo gdje djelotvorna opstrukcija uzrokuje ekonomski gubitak, odgovorna institucija treba se suočiti s tužbom prema redovnom pravu. To ne legitimira opstrukciju nakon što je uz nju povezana cijena.

Čuvajte dokaze. Sačuvajte jedinstvenost i kontinuitet. Uklonite komercijalni veto.

Naše mreže trebaju pouzdane zapise. Ne treba im dopuštenje registra da bi imali budućnost.

Izvori i povijesni zapisi

Izvori pravila u nastavku utvrđuju objavljene zahtjeve i snimljenu raspravu, a ne presuđene nalaze da je određeni registar postupao nezakonito. Pravna tijela utvrđuju primjenjive testove i lijekove; analiza ne izvješćuje o presudi koja poništava procjenu prijenosa RIR temeljenu na potrebama. Dokumenti su pregledani 18. rujna 2026. Datumi u nastavku identificiraju dokument ili događaj, umjesto da pretpostavljaju da trenutna web stranica opisuje svaku raniju transakciju.

[1]: Lu Heng, Napomena 64: Minimalna početna specifikacija, lokalizirana buduća odluka i dobrovoljno usvajanje

[Napomena 65: Primarnost pokrenutog koda]

[Bilješka 72: Zakon o pravima jedinstvenosti koordinacije] 1. srpnja 2026., posebno članak VI. Autorska načela preuzeta su iz dostavljenog Heng.lu Bilješke Potpuni izvoz, izvezeno 3. srpnja 2026.; ta su načela analitički okvir, a ne sudska stajališta.

[2]: R. Housley, J. Curran, G. Huston i D. Conrad, RFC 7020: Sustav registra internetskih brojeva, kolovoz 2013., posebno odjeljak 2. Opisuje upravljanje ograničenim resursima, hijerarhijsku dodjelu i registraciju; to je povijesni tehnički opis, a ne prosudba o odgovornosti privatnog prijenosa.

[3]: APNIC, APNIC Pravila resursa internetskog broja, APNIC-127, verzija 015, 20. veljače 2025., odjeljci 11.1.3 i 11.2.3. Stranica je nakon pregleda označena aktivnom.

[4]: ARIN, Priručnik o politici broja resursa, odjeljci 8.5.2–8.5.7. Na dohvaćenoj stranici prikazano je "Verzija 2025.1 – 3. ožujka 2026."; oba su elementa tog naslova ovdje sačuvana bez tihog usklađivanja. Početna prihvatljivost minimalne veličine, veći/dodatni prijenosi i alternativni kriteriji zasebne su odredbe.

[5]: ZRELO, Politike prijenosa resursa RIPE, listopad 2023., odjeljci 2. i 3.2. Napomena o arhivskom identifikatoru: dohvaćeni URL završava s `ripe-807.pdf`, dok je na omotu PDF-a ispisano "ID dokumenta: ripe-806." Politika je stoga ovdje identificirana naslovom, datumom, odjeljcima i URL-om za dohvaćanje. Ovaj izvor je vizualno provjeren na sve tri stranice.

[6]: APNIC 31, Hong Kong, Policy SIG Sesije 1 & 2 prijepis, 2011., rasprava o zahtjevima za potrebama prijenosa. Geoff Huston eksplicitno je identificirao svoju intervenciju kao individualni doprinos. Citirane riječi Nigela Titleya odnose se na raniji kompromis RIPE politike, a ne na pravnu odluku ili izjavu o svim kasnijim RIPE politikama.

[7]: APNIC, prop-118: Nema potrebe za politikom u regiji APNIC, povijest prijedloga: APNIC 44 rasprava 14. rujna 2017.; napuštanje 28. veljače 2019.

[8]: Tajništvo APNIC, Rasprava zajednice o prop-118, sažetak APNIC 44 rasprave i priloga na listi za slanje, rujan 2017. Navedene potporne i protivne točke snimljeni su argumenti. Izjava o jednom odbijanju odnosi se na prethodnih dvanaest mjeseci u toj povijesnoj raspravi; to nije trenutna statistika ili mjera ukupne komercijalne štete.

[9]: APNIC, Vodič za prijenos IPv4, “Prethodno odobrenje prijenosa” i odredbe o isteku, revidirano 18. rujna 2026.

[10]: ARIN, Podnošenje zahtjeva za prethodno odobrenje prijenosa, procjena predviđenih potreba, ponovna verifikacija, vrijeme odgovora na pregled i trajanje odobrenja, pregledano 18. rujna 2026.

[11]: Lu Heng, Napomena 67: Kad tvrtka za vodosnabdijevanje kaže da vaša kuća pripada njoj, 4. lipnja 2026. Prenosivost na razini resursa razlikuje se od migracije članstva u isporučenom izvozu bilješki.

[12]: Australsko povjerenstvo za tržišno natjecanje i zaštitu potrošača, Zlouporaba tržišne moći, pregledano 18. rujna 2026. Tržišna moć, konkurentska ograničenja, odbijanje poslovanja i ograničenja osnovnih inputa.

[16]: Australija, Zakon o zaštiti tržišnog natjecanja i potrošačima iz 2010., članak 46, kompilacija od 27. kolovoza 2026. Zahtjevi tržišne povezanosti i značajnog smanjenja tržišnog natjecanja moraju se utvrditi za određenu tvrdnju.

[13]: Australija, Zakon o zaštiti tržišnog natjecanja i potrošačima iz 2010., članci 80. i 82, kompilacija od 27. kolovoza 2026. Relevantne sudske zabrane i privatni postupci za naknadu štete; olakšica ovisi o zakonskim uvjetima i činjenicama.

[14]: APNIC, Ugovor o članstvu, klauzule 3.1, 3.3, 5.2 i 5.3, pregledano 18. rujna 2026. Ovo je objavljeni predložak; tužitelj mora utvrditi koji potpisani ugovor i uključeni dokumenti uređuju njegov odnos.

[17]: Australsko povjerenstvo za tržišno natjecanje i zaštitu potrošača, Ugovori, nepošteni ugovorni uvjeti, pokrivenost malih poduzeća i promjene koje počinju 9. studenog 2023. Pravila o početku, zahtjev standardnog obrasca, zakonska isključenja, teritorijalna primjena i okolnosti svakog ugovora zahtijevaju zasebno razmatranje.

[15]: Vrhovni sud Novog Južnog Walesa, papir o mjeri naknade štete zbog povrede ugovora, Tromjesečnik za trgovačko pravo, ožujak–svibanj 2025., posebno rasprava o kompenzacijskom načelu, protučinjeničnom rezultatu, udaljenosti, ublažavanju i dokazu o gubitku. Ovo je materijal s objašnjenjima smješten na sudu, a ne slučaj RIR.

[18]: Vrhovni sud Sjedinjenih Država, American Society of Mechanical Engineers, Inc. protiv Hydrolevel Corp., 456 U.S. 556, 1982, osobito str. 565–576. Primarnu presudu reproducirao Justia. Bavi se antimonopolskom odgovornošću za agente koji djeluju s očiglednim ovlaštenjima; to nije odluka koja se odnosi na RIR.

[19]: Vrhovni sud Sjedinjenih Država, Saveznička cijev & Conduit Corp. protiv Indian Head, Inc., 486 U.S. 492, 1988, osobito str. 499–511. Primarnu presudu reproducirao Justia. Odnosi se na ograničenja Noerrovog imuniteta za osporavano ponašanje privatnog postavljanja standarda, a ne na opće pravilo koje poništava tehničke standarde.

[20]: Lu Heng, Bilješka 70: Zabluda o kontinuitetu registra — Zaštitite glavnu knjigu, a ne vratara, 24. lipnja 2026. Kontinuitet funkcije registra, izolacija sporova i sukcesija RPKI, iz dostavljenog izvoza bilješki.

---

Lu Heng (卢恒) · Note 74 · https://heng.lu/sh-latn/need-base-pre-approval-rir-ipv4-transfer-operator-rights-liability/ · CC BY 4.0

Lu Heng (卢恒) postavio je teoriju decentraliziranog interneta, prekretnicu u povijesti interneta.
