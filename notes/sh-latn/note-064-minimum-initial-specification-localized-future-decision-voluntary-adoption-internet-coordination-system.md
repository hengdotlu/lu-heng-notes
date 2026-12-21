---
title: "Bilješka 64: Minimalna početna specifikacija, lokalne buduće odluke i dobrovoljno usvajanje za sistem koordinacije interneta"
author: "Lu Heng (卢恒)"
note: 64
language: sh-latn
published: 2026-04-18
source: https://heng.lu/sh-latn/minimum-initial-specification-localized-future-decision-voluntary-adoption-internet-coordination-system/
license: CC BY 4.0
credit: "Lu Heng (卢恒), heng.lu"
---

# Bilješka 64: Minimalna početna specifikacija, lokalne buduće odluke i dobrovoljno usvajanje za sistem koordinacije interneta

Lu Heng (卢恒) — heng.lu — 2026-04-18

Sažetak

Ovaj dokument opisuje obrazac dizajna za sisteme koordinacije interneta čija je svrha da obezbijede zajedničke tehničke referentne tačke, a da pritom ne stvore trajnu vlast iznad učesnika koji te sisteme pokreću. Definiše tri međusobno povezana načela: Minimalnu početnu specifikaciju, Lokalnu buduću odluku i Dobrovoljno usvajanje.

Po ovom modelu, Početna specifikacija definiše samo deterministička, lokalno provjerljiva pravila potrebna za jedinstvenost, interoperabilnost, zajedničku sigurnost i bezbjednost. Nakon Početne specifikacije buduće promjene ne odobrava nikakvo centralno tijelo. Njih usvajaju, ignorišu, račvaju ili napuštaju učesnici koji pokreću izvršni kod.

Neusvajanje nije prekršaj. Učesnik koji ne usvoji kasniju promjenu ostaje u svom postojećem skupu kompatibilnosti. Učesnik koji emituje stanje koje nije valjano po determinističkim pravilima koja prihvata neki drugi učesnik, taj drugi učesnik smije lokalno ignorisati. Posljedica je izbor kompatibilnosti, račvanje (fork), izolacija ili selektivna interoperabilnost, a ne institucionalna kazna.

Ovaj dokument ne definiše mrežni protokol. On utvrđuje najbolju aktuelnu praksu (Best Current Practice) za dizajn protokola, registara, sistema identifikatora i koordinacionih mehanizama koji ne smiju postati trajne institucije upravljanja.

1. Uvod

Mnogi internet sistemi nastaju s uskom tehničkom svrhom: da nezavisnim akterima omoguće interoperabilnost kroz zajedničku referentnu tačku, prostor identifikatora, pravilo validacije ili zapis nalik registru. S vremenom takvi sistemi često nagomilaju vlast koja za početnu interoperabilnost nikada nije bila potrebna.

To se obično dešava u tri koraka.

Prvo, buduća pitanja se smještaju u osnivački sloj prije nego što su tehnički nužna.

Drugo, izbori koje bi trebalo da donose učesnici koji pokreću sopstvene sisteme postaju zavisni od priznanja, tumačenja ili odluka o statusu nekog trajnog tijela.

Treće, objavljivanje, registracija, preporuka ili proceduralno odobrenje tretiraju se kao dovoljni da stvore operativnu obavezu, čak i kada učesnici tu promjenu nisu usvojili u sistemima koje pokreću.

Rezultat je krhak sistem. Tehnički referentni sloj postaje sloj upravljanja. Čuvar evidencije postaje vratar. Koordinacioni artefakt postaje izvor buduće kontrole.

Ovaj dokument predlaže drugačiju disciplinu dizajna:

– Minimalna početna specifikacija: specifikovati samo deterministička zajednička pravila potrebna za osnovnu interoperabilnost, jedinstvenost, zajedničku sigurnost i bezbjednost.

– Lokalna buduća odluka: nakon Početne specifikacije buduće izbore ostaviti učesnicima koji pokreću izvršni kod. Učesnik smije da usvoji, odbije, račva, isključi se ili selektivno ostvaruje interoperabilnost. Nijedan učesnik ne može promijeniti interoperabilnost drugih učesnika koji i dalje pokreću međusobno kompatibilna pravila.

– Dobrovoljno usvajanje: kasnija promjena postaje stvarna samo kroz implementaciju, rad, validaciju i usvajanje od strane učesnika koji pokreću izvršni kod.

Ova načela su međusobno povezana. Sistem koji na početku specifikuje previše unaprijed ugrađuje buduću kontrolu u zajednički sloj. Sistem koji ostavi trajni sloj priznavanja omogućava da se vlast vrati nakon uvođenja. Sistem koji objavljivanje tretira kao stvarnost pretvara dokumentaciju u naredbu.

Intuicija dizajna je jednostavna: o valjanosti moraju odlučivati deterministička pravila koja učesnici mogu lokalno provjeriti. Učesnik smije da usvoji kasniju promjenu, da je odbije, da se račva, da se isključi ili da selektivno ostvaruje interoperabilnost. Najviše što može jeste da sam sebe izdvoji iz skupa kompatibilnosti. Odbijanjem promjene ne može razbiti interoperabilnost drugih učesnika koji i dalje pokreću međusobno kompatibilan kod.

To je ista opšta pouka koja se vidi u sistemima kao što je Bitcoin: pravila konsenzusa sprovode oni koji pokreću kod za validaciju, a ne institucija koja stoji iznad njih.

2. Opseg

Ovaj dokument se primjenjuje na sisteme koordinacije interneta, uključujući, ali ne ograničavajući se na, zajedničke registre, sisteme identifikatora, okvire za imenovanje i numerisanje, mehanizme za proširenje protokola, sisteme dokaza kontrole, sisteme prenosivosti i druge arhitekture u kojima se nezavisni akteri oslanjaju na zajedničku tehničku referentnu tačku.

Ovaj dokument ne zastupa stav protiv zajedničkih pravila. On tvrdi da zajednička pravila treba da budu deterministička, minimalna, lokalno provjerljiva i ograničena na ono što je sistemu zaista potrebno da bi radio.

Ovaj dokument ne zahtijeva blockchain, distribuiranu glavnu knjigu niti bilo koju konkretnu tehnologiju. On zahtijeva jedno svojstvo dizajna: učesnici treba da mogu da utvrde valjanost lokalnom primjenom Početne specifikacije, bez traženja dozvole ili statusa od bilo koje stalne vlasti.

3. Konvencije i definicije

3.1. Jezik zahtjeva

Termini zahtjeva pisani velikim slovima u ovom dokumentu tumače se u smislu koji definiše BCP 14, konkretno RFC 2119 i RFC 8174.

3.2. Terminologija

Početna specifikacija:

Skup pravila, struktura podataka, formata, invarijanti, procedura validacije i pravila prelaza potrebnih za prvo uvođenje sistema.

Zajednički sloj:

Minimalni zajednički skup pravila ili referentna struktura potrebna da bi nezavisni učesnici ostvarili interoperabilnost. Zajednički sloj nije institucija. To je tehnička suština koju učesnici implementiraju i provjeravaju.

Determinističko pravilo validacije:

Pravilo koje učesniku omogućava da lokalnim izračunavanjem ili lokalnom provjerom odluči da li je stanje, zapis, prelaz, tvrdnja ili poruka valjana po određenom skupu pravila.

Globalna invarijanta:

Svojstvo koje mora ostati zajedničko unutar skupa kompatibilnosti da bi se očuvali jedinstvenost, osnovna interoperabilnost, zajednička sigurnost ili bezbjednost.

Učesnik:

Operater, implementacija, čvor, mreža, organizacija ili drugi akter koji pokreće, provjerava, uvodi sistem ili se na njega oslanja.

Skup kompatibilnosti:

Grupa učesnika čija im implementirana pravila validacije omogućavaju interoperabilnost. Kasnija promjena može stvoriti novi skup kompatibilnosti ako je jedni učesnici usvoje, a drugi ne.

Usvajanje:

Stvarna implementacija, uvođenje, validacija i upotreba od strane učesnika koji pokreću sistem.

Neusvajanje:

Izbor učesnika da predloženu promjenu ne implementira niti koristi. Neusvajanje ne stvara status nevaljanosti. Ono samo znači da se učesnik nije pridružio skupu kompatibilnosti koji je ta promjena stvorila.

Lokalno odbacivanje:

Lokalna odluka učesnika da ignoriše, odbaci ili ne ostvaruje interoperabilnost sa stanjem, porukom, zapisom ili prelazom koji je nevaljan ili nekompatibilan po pravilima validacije koja on pokreće.

Račvanje (fork):

Razilaženje u pravilima validacije ili operativnoj praksi koje stvara dva ili više skupova kompatibilnosti.

Koordinacioni artefakt:

Dokument, unos u registru, preporuka, napomena o implementaciji, profil, referentna implementacija ili drugi artefakt koji pomaže učesnicima da se koordinišu. Koordinacioni artefakt ne stvara obavezujuću operativnu stvarnost osim ako ga učesnici ne usvoje u sistemima koje pokreću.

4. Opis problema

Dizajneri često pokušavaju da smanje buduću neizvjesnost tako što u osnivački sloj upišu previše ili tako što ostave trajno tijelo da tumači buduća pitanja. To djeluje razborito. Često je opasno.

Prekomjerna specifikacija u osnivačkom sloju ima tri cijene.

Prvo, ona premješta buduće izbore u zajednički sloj, gdje je promjena teža, a zarobljavanje (preuzimanje) ima veći učinak.

Drugo, ona stvara nejasnoću između tehničke valjanosti i institucionalnog priznanja.

Treće, ona podstiče tijelo koje vodi evidenciju, objavljuje dokumente ili okuplja učesnike da te radnje tretira kao vlast nad budućom stvarnošću.

Isti problem javlja se i nakon uvođenja. Ako sistem zahtijeva trajno tijelo koje odobrava promjene, utvrđuje status ili tumači redovan rad, sistem je stvorio kontrolni sloj nakon osnivanja. Taj sloj može početi kao administracija. Može postati upravljanje. Potom može postati usko grlo.

Cilj dizajna u ovom dokumentu nije bolja institucionalna diskrecija. Cilj dizajna je da potreba za tom diskrecijom uopšte ne postoji.

Dobro dizajniran sistem koordinacije interneta treba da na početku definiše deterministička, lokalno provjerljiva pravila valjanosti; da izbore koji nisu invarijante ostavi izvan zajedničkog sloja; i da dozvoli da kasnije promjene postanu stvarne tek kada ih učesnici dobrovoljno usvoje u sistemima koje pokreću.

5. Načelo 1: Minimalna početna specifikacija

5.1. Iskaz

Početna specifikacija treba da definiše samo minimalna deterministička zajednička pravila potrebna za osnovnu interoperabilnost, jedinstvenost, zajedničku sigurnost i bezbjednost (SHOULD).

5.2. Zahtjevi

Dizajn koji primjenjuje ovo načelo:

1. mora izričito navesti svoje globalne invarijante (MUST).

2. mora definisati deterministička pravila validacije za svaku globalnu invarijantu (MUST).

3. ne smije uvrstiti pravilo u Početnu specifikaciju osim ako je to pravilo potrebno za očuvanje navedene globalne invarijante ili za omogućavanje prvog uvođenja (MUST NOT).

4. mora odvojiti pravila validacije od preferencija politike, poslovnih aranžmana, institucionalnih uloga, upravljačkih ambicija i diskrecione procjene (MUST).

5. mora omogućiti učesnicima da redovnu valjanost provjere lokalno, bez pitanja ijedne institucije, registra, komiteta, tijela za politike ili druge vlasti (MUST).

6. treba da definiše strukture podataka, potpise, dokaze, pravila prelaza stanja, pravila za sukobe ili druge mehanizme potrebne za lokalnu provjeru (SHOULD).

7. treba da definiše signaliziranje proširenja, verzionisanje, označavanje kompatibilnosti ili identifikaciju račvanja tamo gdje se buduće varijacije mogu predvidjeti (SHOULD).

8. mora obezbijediti da potrebni koordinacioni artefakti budu prenosivi, provjerljivi, ponovljivi i zamjenjivi (MUST).

9. treba da daje prednost objektivnim, mašinski provjerljivim uslovima nad subjektivnom procjenom zasluga (SHOULD).

10. ne smije buduće institucionalno priznanje učiniti jedinim putem kojim se valjano stanje može saznati, evidentirati ili koristiti (MUST NOT).

5.3. Posljedice za dizajn

Minimalna početna specifikacija ne znači nejasnu specifikaciju. Ona znači strogu specifikaciju samo onoga što mora biti zajedničko.

Sistemu je i dalje potrebno dovoljno zajedničke strukture da bi radio. Disciplina se sastoji u tome da se razlikuje:

– šta mora biti zajedničko radi jedinstvenosti, interoperabilnosti, zajedničke sigurnosti i bezbjednosti; i

– šta može ostati izvan zajedničkog sloja jer se tiče preferencija operatera, poslovne prakse, vremena uvođenja ili kasnijeg izbora o usvajanju.

Dizajn koji ne može jasno iskazati svoje globalne invarijante i deterministička pravila validacije treba da pođe od pretpostavke da je specifikovao previše diskrecije, a premalo provjerljive suštine.

6. Načelo 2: Lokalna buduća odluka

6.1. Iskaz

Nakon Početne specifikacije, buduće odluke treba da ostanu lokalne, kod učesnika koji pokreću izvršni kod (SHOULD). Buduća odluka stupa na snagu samo za onaj skup kompatibilnosti čiji je učesnici usvoje. Nikakva trajna vlast nije potrebna da je odobri, a neusvajanje ne stvara status nevaljanosti.

6.2. Zahtjevi

Dizajn koji primjenjuje ovo načelo:

1. ne smije zahtijevati od učesnika da pribave dozvolu postojeće institucije, registra, komiteta, upravnog odbora, tijela za politike ili druge vlasti za izbore koji ne mijenjaju deterministička pravila validacije skupa kompatibilnosti u kojem učestvuju (MUST NOT).

2. ne smije stvoriti stalno tijelo čije je priznanje jedini put kojim kasnija promjena može postati operativno stvarna (MUST NOT).

3. mora razlikovati valjanost po Početnoj specifikaciji od kompatibilnosti s kasnijom neobaveznom promjenom (MUST).

4. ne smije tretirati neusvajanje kasnije promjene kao nevaljanost (MUST NOT).

5. mora omogućiti učesnicima da ostanu u postojećem skupu kompatibilnosti kada ne usvoje kasniju promjenu (MUST).

6. mora omogućiti učesnicima da se pridruže novom skupu kompatibilnosti usvajanjem novih pravila validacije ili operativnih profila (MUST).

7. mora omogućiti učesnicima da lokalno odbace stanja, zapise, prelaze ili poruke koji su nevaljani ili nekompatibilni po pravilima validacije koja pokreću (MUST).

8. ne smije ovlastiti nijednu instituciju, registar, komitet, tijelo za politike ili drugog aktera da proglasi učesnika nevaljanim samo zato što je odbio kasniju promjenu (MUST NOT).

9. treba da račvanja, verzije, profile ili skupove kompatibilnosti učini eksplicitnim, kako bi učesnici znali koja pravila pokreću i s kojim drugim učesnicima mogu ostvariti interoperabilnost (SHOULD).

10. treba da izbjegava svaki dizajn u kojem postojeći čuvar evidencije može spriječiti inače valjane učesnike da i dalje ostvaruju interoperabilnost (SHOULD).

6.3. Posljedice za dizajn

Lokalna buduća odluka ne znači da centralna vlast raspodjeljuje buduće odluke lokalnim akterima. Ona znači da je sistem dizajniran tako da, nakon Početne specifikacije, redovni budući izbori takvu raspodjelu uopšte ne zahtijevaju.

Početna specifikacija unaprijed obavlja posao ograničavanja. Ona definiše minimalne invarijante potrebne za jedinstvenost, interoperabilnost, zajedničku sigurnost i bezbjednost. Sve ostalo ostaje izvan zajedničkog sloja.

Buduće promjene ne odobravaju se centralno. Njih usvajaju, ignorišu, račvaju ili napuštaju učesnici koji pokreću izvršni kod.

Učesnik koji odbije promjenu može ostati izvan skupa kompatibilnosti koji je ta promjena stvorila. Može se isključiti od drugih. Može nastaviti u starijem skupu kompatibilnosti. Može se račvati. Može selektivno ostvarivati interoperabilnost. Ali ne može razbiti interoperabilnost drugih učesnika koji i dalje pokreću međusobno kompatibilna pravila.

Posljedica nevaljanog ili nekompatibilnog stanja je lokalno odbacivanje, a ne kazna. Niko ne mora da odlučuje da je neki učesnik u lošem statusu. Učesnik koji pokreće kompatibilna pravila validacije jednostavno ne prihvata nevaljano ili nekompatibilno stanje.

7. Načelo 3: Dobrovoljno usvajanje

7.1. Iskaz

Promjene u sistemu koordinacije interneta treba da postanu operativno stvarne kroz implementaciju, validaciju, uvođenje i usvajanje od strane učesnika, a ne samo objavljivanjem ili proglašenjem (SHOULD).

7.2. Zahtjevi

Dizajn koji primjenjuje ovo načelo:

1. ne smije tretirati objavljivanje, registraciju, preporuku, odobrenje na sastanku ili proceduralno odobrenje kao dovoljne za stvaranje univerzalne operativne obaveze (MUST NOT).

2. mora omogućiti da nova pravila, proširenja, profile ili procedure postepeno uvode učesnici koji odluče da ih pokreću (MUST).

3. mora omogućiti učesnicima da odbiju kasniju promjenu a da time ne steknu status nevaljanosti, sve dok njihovi sopstveni prelazi stanja zadovoljavaju deterministička pravila validacije njihovog skupa kompatibilnosti (MUST).

4. mora omogućiti učesnicima da nastave da koriste stariji skup kompatibilnosti tamo gdje Početna specifikacija dozvoljava takav kontinuitet (MUST).

5. mora omogućiti učesnicima koji pokreću jedan skup kompatibilnosti da lokalno odbace ili ignorišu stanje iz drugog skupa kompatibilnosti kada su pravila nekompatibilna (MUST).

6. treba da definiše puteve usvajanja za velike promjene, uključujući signaliziranje verzije, označavanje kompatibilnosti, smjernice za prelaz i testne vektore (SHOULD).

7. treba da definiše puteve odbijanja za velike promjene, uključujući način na koji učesnici koji ne usvajaju promjenu nastavljaju rad, identifikuju svoj skup kompatibilnosti i izbjegavaju dvosmislenu interoperabilnost (SHOULD).

8. mora obezbijediti da se iz potrebnih koordinacionih artefakata može izaći i da se oni mogu prenijeti, preslikati, ponovo implementirati ili zamijeniti bez nemogućeg troška prelaza (MUST).

9. treba da obezbijedi da registri, zapisi, preporuke i koordinacioni artefakti opisuju usvojenu stvarnost, a ne da proglašenjem prizivaju u postojanje neusvojenu buduću stvarnost (SHOULD).

10. mora izbjeći dizajniranje sistema u kojem je jedini način da promjena postane stvarna prethodno priznanje od strane postojećeg tijela (MUST).

7.3. Posljedice za dizajn

Dobrovoljno usvajanje je operativni test toga da li je promjena korisna, podnošljiva i kompatibilna sa stvarnim uvođenjem.

Prijedlog nije stvarnost. Preporuka nije stvarnost. Ažuriranje registra nije stvarnost. Dokument nije stvarnost. Stvarnost nastaje kada učesnici implementiraju, validiraju, uvedu promjenu i počnu da se na nju oslanjaju.

Neusvajanje ne stvara nikakav status prekršaja. Ono stvara samo činjenicu: učesnik se nije pridružio skupu kompatibilnosti koji je promjena stvorila.

Ovo ne ukida procese standardizacije, registre, dokumentaciju niti reviziju. Ono ograničava njihovu pretenziju. Oni smiju pomagati učesnicima da se koordinišu. Smiju objavljivati referentni materijal. Smiju opisivati usvajanje. Smiju davati preporuke. Ne smiju samim proglašenjem učiniti neusvojenu buduću stvarnost obavezujućom za učesnike koji je ne pokreću.

8. Odnos među tri načela

Tri načela se međusobno pojačavaju i nisu djelotvorna kada stoje sama.

Minimalna početna specifikacija obezbjeđuje da zajednički sloj sadrži deterministička pravila validacije, a ne diskrecionu vlast.

Lokalna buduća odluka obezbjeđuje da budući izbori ostanu kod učesnika koji pokreću izvršni kod, umjesto da ih ponovo zarobi centralni sloj odobravanja.

Dobrovoljno usvajanje obezbjeđuje da kasnija promjena mora preživjeti susret s implementacijom i upotrebom.

Sistem koji usvoji samo jedno ili dva od ovih načela može drugim sredstvima reprodukovati istu centralizaciju.

– Minimalna početna specifikacija bez Lokalne buduće odluke i dalje može dozvoliti da se vlast nagomila nakon uvođenja.

– Lokalna buduća odluka bez Minimalne početne specifikacije može proizvesti nejasnoću, jer učesnici ne mogu lokalno utvrditi valjanost.

– Dobrovoljno usvajanje bez determinističke validacije može proizvesti zbrku, jer učesnici ne mogu razlikovati kompatibilnu varijaciju od nevaljanog stanja.

– Deterministička validacija bez izlaza, prenosivosti ili zamjenjivosti i dalje može proizvesti zaključavanje ako iz artefakata za vođenje evidencije postane nemoguće izaći.

Zajedno, ova načela daju sistem u kojem je zajednički sloj tanak, valjanost se provjerava lokalno, buduće promjene su dobrovoljne, a nijedna stalna institucija nije potrebna da odlučuje o redovnom radu.

9. Preporučeni obrazac dizajna

9.1. Deterministički zajednički sloj

Zajednički sloj treba da bude ograničen na (SHOULD):

– stabilnu semantiku identifikatora;

– deterministička pravila valjanosti;

– pravila za rješavanje sukoba potrebna za očuvanje jedinstvenosti;

– zahtjeve interoperabilnosti na nivou prenosa ili protokola;

– zajedničke bezbjednosne invarijante;

– mehanizme dokaza kontrole, tamo gdje su potrebni;

– prenosive i provjerljive formate zapisa, tamo gdje su zapisi potrebni;

– signaliziranje proširenja i identifikaciju skupa kompatibilnosti.

Zajednički sloj ne bi trebalo da sadrži (SHOULD NOT):

– pravila poslovnog modela;

– pravila o cijenama;

– regionalne političke preferencije;

– ideologiju podobnosti koja nije povezana s tehničkim invarijantama;

– diskrecione ovlasti sprovođenja;

– subjektivne procjene zasluga;

– širenje institucionalne misije;

– bilo koje pravilo čija je primarna funkcija očuvanje vlasti postojećeg tijela.

9.2. Prostor odlučivanja operatera

Sljedeće treba da ostane izvan zajedničkog sloja, osim ako neposredno mijenja neku navedenu globalnu invarijantu (SHOULD):

– vrijeme uvođenja;

– komercijalna upotreba;

– geografija klijenata;

– aranžmani zakupa (leasing), finansiranja ili prijenosa;

– lokalne preferencije o podobnosti;

– redoslijed operativnih koraka;

– praksa rutiranja koja nije potrebna za zajedničku valjanost;

– poslovni model;

– organizaciona struktura;

– vrijeme dobrovoljne migracije;

– neobavezni profili ili proširenja.

Učesnici u ovim oblastima smiju napraviti različite izbore (MAY). Ti izbori mogu proizvesti različite skupove kompatibilnosti, poslovne odnose, peering aranžmane ili operativne zajednice. Oni ne stvaraju nevaljanost osim ako krše deterministička pravila validacije u nekom skupu kompatibilnosti.

9.3. Petlja usvajanja

Gdje je to izvodljivo, poželjan redoslijed za bitnu promjenu sistema je:

1. prijedlog;

2. implementacija;

3. testni vektori ili deterministička metoda provjere;

4. ograničeno uvođenje kod voljnih učesnika;

5. posmatranje učinaka na interoperabilnost i bezbjednost;

6. označavanje skupa kompatibilnosti;

7. dokumentacija ili preporuka koja opisuje usvojenu stvarnost.

Koordinacioni artefakt treba da slijedi usvajanje, a ne da pokušava da ga preduhitri (SHOULD).

9.4. Izlaz, račvanje i prenosivost

Usaglašeni dizajn treba da izlaz, račvanje i prenosivost tretira kao redovne zahtjeve dizajna, a ne kao neuspjehe (SHOULD).

Sistem treba da definiše kako učesnik može (SHOULD):

– nastaviti u starijem skupu kompatibilnosti;

– usvojiti noviji skup kompatibilnosti;

– račvati se u drugačiji skup kompatibilnosti;

– prenijeti zapise, identifikatore, dokaze ili operativno stanje;

– provjeriti valjanost zapisa bez oslanjanja na postojećeg čuvara evidencije;

– selektivno ostvarivati interoperabilnost tamo gdje kompatibilnost to dozvoljava.

Sistem iz kojeg se ne može izaći niti se može račvati a da se ne uništi valjani rad vjerovatno je sakrio moć upravljanja unutar svoje funkcije vođenja evidencije.

10. Primjenjivost i ograničenja

Ovaj obrazac dizajna posebno je primjenjiv tamo gdje:

– je sistem višeakterski i obuhvata više jurisdikcija;

– je nezavisno uvođenje važno;

– koordinacioni sloj treba da ostane tanak;

– su buduće varijacije vjerovatne, ali se ne mogu detaljno predvidjeti;

– bi zaključavanje stvorilo rizik za upravljanje;

– se valjanost može učiniti determinističkom ili lokalno provjerljivom.

Možda je manje neposredno primjenjiv tamo gdje:

– je jedan administrativni domen zamišljena arhitektura;

– snažno povezivanje u realnom vremenu zahtijeva ujednačeno ponašanje u svakom trenutku;

– pitanja zaštite života zahtijevaju trenutnu globalnu ujednačenost;

– se valjanost ne može lokalno provjeriti nijednim praktičnim mehanizmom.

Čak i u takvim slučajevima dizajneri treba da i dalje, gdje god je moguće, minimizuju zajednički sloj i izbjegavaju diskrecionu buduću kontrolu (SHOULD).

11. Šta nije cilj

Ovaj dokument:

– ne zabranjuje svaku koordinaciju;

– ne zabranjuje sve zajedničke registre;

– ne zahtijeva blockchain niti tehnologiju distribuirane glavne knjige;

– ne garantuje konsenzus;

– ne garantuje političku neutralnost;

– ne zahtijeva od svih učesnika da usvoje svaku kasniju promjenu;

– ne tretira odbijanje usvajanja kao nevaljanost;

– ne legitimiše nekompatibilno lokalno ponašanje uz istovremeno pozivanje na kompatibilnost;

– ne ukida potrebu za zajedničkim pravilima ključnim za bezbjednost.

12. Bezbjednosna razmatranja

Tanji koordinacioni sloj može smanjiti rizik od zarobljavanja, suziti domet štete od institucionalne greške i poboljšati zamjenjivost. Međutim, veća lokalna diskrecija može stvoriti i neujednačen bezbjednosni položaj, puteve za snižavanje nivoa zaštite (downgrade), pritisak ka fragmentaciji, dvosmislene tvrdnje o kompatibilnosti i nebezbjedna račvanja.

Dizajneri koji primjenjuju ovaj dokument stoga moraju izričito specifikovati bezbjednosne invarijante (MUST). Posebno:

– zahtjevi za autentifikaciju i autorizaciju potrebni za zajedničku valjanost moraju biti deterministički i lokalno provjerljivi (MUST);

– pregovaranje o verziji i obrada proširenja moraju izbjegavati tiho spuštanje na nižu verziju tamo gdje je to pitanje sigurnosti (MUST);

– putevi odbijanja, račvanja (fork) i zamjene moraju se analizirati s obzirom na rizik od zloupotrebe i uskraćivanja usluge (MUST);

– oznake kompatibilnosti trebalo bi da budu dovoljno jasne da spriječe slučajnu interoperaciju između nekompatibilnih skupova pravila (SHOULD);

– lokalnom odstupanju ne smije se dozvoliti da lažno tvrdi kompatibilnost sa skupom pravila koji ne zadovoljava (MUST NOT).

Postojanje sigurnosnih izuzetaka ne opravdava opšti sloj dozvola. Ono opravdava samo deterministička sigurnosna pravila neophodna za očuvanje navedenih globalnih invarijanti.

13. Razmatranja u vezi s IANA-om

Ovaj dokument ne zahtijeva nikakve radnje IANA-e.

14. Reference

14.1. Normativne reference

– RFC 2119 — Bradner, S., Key words for use in RFCs to Indicate Requirement Levels, BCP 14, RFC 2119.

– RFC 8174 — Leiba, B., Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words, BCP 14, RFC 8174.

14.2. Informativne reference

– RFC 6709 — Carpenter, B. and B. Aboba, Design Considerations for Protocol Extensions, RFC 6709.

– RFC 7282 — Resnick, P., On Consensus and Humming in the IETF, RFC 7282.

Dodatak A. Kontrolna lista za dizajn

Dizajn koji tvrdi da je usklađen s ovim dokumentom trebalo bi da može jasno odgovoriti na sljedeća pitanja (SHOULD):

1. Koje su globalne invarijante?

2. Koja deterministička pravila validacije čuvaju te globalne invarijante?

3. Koja su pravila u početnoj specifikaciji strogo neophodna za prvo uvođenje u rad?

4. Koja su buduća pitanja namjerno ostavljena izvan zajedničkog sloja?

5. Koje buduće izbore učesnici mogu napraviti a da ne promijene skup kompatibilnosti u kojem se nalaze?

6. Kako učesnik usvaja kasniju promjenu?

7. Kako učesnik odbija kasniju promjenu a da mu se ne dodijeli status nevaljanosti?

8. Kako se skupovi kompatibilnosti označavaju ili otkrivaju?

9. Kako funkcioniše lokalno odbacivanje kada je stanje nevaljano ili nekompatibilno prema pravilima koja učesnik izvršava?

10. Koji je put račvanja?

11. Koji je put prenosivosti?

12. Koji je put izlaska iz bilo kog obaveznog koordinacionog artefakta?

13. Mogu li učesnici provjeriti uobičajenu valjanost a da se ne oslanjaju na postojećeg vodioca evidencije?

14. Opisuju li evidencije i koordinacioni artefakti usvojenu stvarnost, ili pokušavaju da deklaracijom stvore neusvojenu buduću stvarnost?

15. Je li sistem sveo na minimum broj odluka ugrađenih u zajednički sloj?

16. Je li sistem izbjegao svaki trajni autoritet koji određuje uobičajeni status učesnika?

Adresa autora

H. Lu

[TBD]

---

Lu Heng (卢恒) · Note 64 · https://heng.lu/sh-latn/minimum-initial-specification-localized-future-decision-voluntary-adoption-internet-coordination-system/ · CC BY 4.0

Lu Heng (卢恒) postavio je teoriju decentraliziranog interneta, prekretnicu u povijesti interneta.
