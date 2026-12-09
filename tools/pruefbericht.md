# Prüfbericht Inhalte

1263 Prüfungen: **1064 im Korpus belegt**, **164 per Analogie bestätigt**, **0 Fehler**, 27 von Hand bestätigt, 0 zum Nachprüfen, 8 nicht belegt (nur Rechtschreibung geprüft).

Analogie heißt: Die Form ist im Korpus nicht belegt, aber ähnliche Wörter mit derselben Endung bilden sie genauso.

Erzeugt mit `python3 tools/validate.py`. Quellen: Hunspell pl_PL (LibreOffice/sjp.pl), UD_Polish-PDB und UD_Polish-LFG (CC BY-SA 4.0 bzw. GPL 3), FrequencyWords (OpenSubtitles 2018).

## Fehler (0)

Keine.

## Zum Nachprüfen (0)

Keine.

## Nicht belegt (8)

| Bereich | Element | Prüfung | Detail |
| --- | --- | --- | --- |
| Zuhause | L5 żelazko | Genus | Wort nicht im Korpus |
| Zuhause | L8 przeprowadzka | Genus | Wort nicht im Korpus |
| Zuhause | L9 wieszak | Genus | Wort nicht im Korpus |
| Zuhause | L5 odkurzać/odkurzyć | Aspekt odkurzać | Wort nicht im Korpus |
| Zuhause | L5 odkurzać/odkurzyć | Aspekt odkurzyć | Wort nicht im Korpus |
| Zuhause | L7 pożyczać/pożyczyć | Aspekt pożyczać | Wort nicht im Korpus |
| Zuhause | L10 dekorować/udekorować | Aspekt udekorować | Wort nicht im Korpus |
| Zuhause | L7 d201: Otwieram drzwi ___. | Form listonoszowi (listonosz|Case=Dat|Number=Sing) | Wort bekannt, diese Form nicht belegt |

## Von Hand bestätigt (tools/geprueft.tsv) (27)

| Bereich | Element | Prüfung | Detail |
| --- | --- | --- | --- |
| Küche & Essen | L4 dżem | Genus | maskulin (ten dżem), Endung auf Konsonant |
| Küche & Essen | L5 mikser | Genus | maskulin (ten mikser), Endung auf Konsonant |
| Küche & Essen | L1 jeść/zjeść | Präsens 1. Person (jem) | jeść ist unregelmäßig: jem, jesz, je, jemy, jecie, jedzą |
| Küche & Essen | L2 kroić/pokroić | Präsens 1. Person (kroję) | Verben auf -oić schieben ein j ein: kroić → kroję (wie stoić → stoję) |
| Küche & Essen | L2 myć/umyć | Präsens 2. Person (myjesz) | einsilbige Verben auf -yć: myć → myję, myjesz (wie pić → piję) |
| Küche & Essen | L3 piec/upiec | Präsens 1. Person (piekę) | piec: piekę, pieczesz, piecze … pieką (k/cz-Wechsel) |
| Küche & Essen | L3 piec/upiec | Präsens 2. Person (pieczesz) | wie piekę |
| Küche & Essen | L9 mrozić/zamrozić | Präsens 1. Person (mrożę) | z wird vor -ę zu ż: mrozić → mrożę (wie wozić → wożę) |
| Küche & Essen | L10 słodzić/posłodzić | Aspekt posłodzić | perfektiver Partner von słodzić (Vorsilbe po-) |
| Küche & Essen | L2 d14: Dodaję ___ do zupy. | Form sól (sól|Case=Acc|Number=Sing) | Feminine Nomen auf Konsonant: Akkusativ = Nominativ (sól, noc, rzecz) |
| Küche & Essen | L3 d33: Jutro ___ ciasto i przyniosę je do pracy. | Form upiekę (upiec|Aspect=Perf|Person=1|Number=Sing|Tense=Fut|VerbForm=Fin) | wie piekę |
| Küche & Essen | L3 d35: Za chwilę ___ jabłko i dam ci kawałek. | Form pokroję (pokroić|Aspect=Perf|Person=1|Number=Sing|Tense=Fut|VerbForm=Fin) | wie kroję |
| Küche & Essen | L4 d44: My ___ śniadanie o ósmej. | Form zjedliśmy (zjeść|Tense=Past|Number=Plur|Person=1) | Der Stamm jadł- wird im Plural männlich zu jedl-: jedli, zjedliśmy |
| Küche & Essen | L7 d77: Pomagam ___ w kuchni. | Form bratu (brat|Case=Dat|Number=Sing) | brat gehört zu den Nomen mit Dativ auf -u (bratu, ojcu, panu, psu) |
| Küche & Essen | L7 d78: Kelner podaje ___ menu. | Form gościowi (gość|Case=Dat|Number=Sing) | gość → gościowi (Dativ maskulin auf -owi) |
| Küche & Essen | L8 d88: Wieczorem ___ naczynia. | Form zmyję (zmyć|Aspect=Perf|Person=1|Number=Sing|Tense=Fut|VerbForm=Fin) | wie myję |
| Küche & Essen | L8 d91: Kiedy ___ kuchnię? | Form posprzątasz (posprzątać|Aspect=Perf|Person=2|Number=Sing|Tense=Fut|VerbForm=Fin) | -ać-Verb: posprzątam, posprzątasz (wie sprzątam, sprzątasz) |
| Zuhause | L1 pisać/napisać | Präsens 2. Person (piszesz) | Verben mit Konsonantenwechsel s → sz: pisać → piszę, piszesz (wie czesać) |
| Zuhause | L3 kąpać/wykąpać | Präsens 1. Person (kąpię) | kąpać wechselt p → pi: kąpię, kąpiesz (wie kopać → kopię) |
| Zuhause | L3 kąpać/wykąpać | Präsens 2. Person (kąpiesz) | wie kąpię |
| Zuhause | L3 prać/wyprać | Präsens 1. Person (piorę) | prać ist unregelmäßig: piorę, pierzesz, pierze … piorą (wie brać → biorę) |
| Zuhause | L3 prać/wyprać | Präsens 2. Person (pierzesz) | wie piorę |
| Zuhause | L3 czesać/uczesać | Präsens 1. Person (czeszę) | s wird vor -ę zu sz: czesać → czeszę, czeszesz (wie pisać → piszę) |
| Zuhause | L3 czesać/uczesać | Präsens 2. Person (czeszesz) | wie czeszę |
| Zuhause | L6 chować/schować | Präsens 1. Person (chowam) | chować bildet das Präsens auf -am: chowam, chowasz (Ausnahme zu -ować → -uję) |
| Zuhause | L3 d153: Ja ___ dziecko. | Form kąpię (kąpać|Person=1|Number=Sing|Tense=Pres|VerbForm=Fin) | kąpać wechselt p → pi: kąpię, kąpiesz (wie kopać → kopię) |
| Zuhause | L3 d155: Ty ___ ręczniki? | Form pierzesz (prać|Person=2|Number=Sing|Tense=Pres|VerbForm=Fin) | wie piorę |

## Per Analogie bestätigt (164)

| Bereich | Element | Prüfung | Detail |
| --- | --- | --- | --- |
| Küche & Essen | L1 gotować/ugotować | Präsens 2. Person (gotujesz) | wie 27 von 28 Wörtern auf -ować |
| Küche & Essen | L2 kupować/kupić | Präsens 2. Person (kupujesz) | wie 27 von 28 Wörtern auf -ować |
| Küche & Essen | L2 kroić/pokroić | Präsens 2. Person (kroisz) | wie 3 von 3 Wörtern auf -oić |
| Küche & Essen | L2 dodawać/dodać | Präsens 1. Person (dodaję) | wie 15 von 15 Wörtern auf -awać |
| Küche & Essen | L2 dodawać/dodać | Präsens 2. Person (dodajesz) | wie 5 von 5 Wörtern auf -awać |
| Küche & Essen | L3 smażyć/usmażyć | Präsens 1. Person (smażę) | wie 3 von 4 Wörtern auf -żyć |
| Küche & Essen | L3 mieszać/wymieszać | Präsens 1. Person (mieszam) | wie 5 von 5 Wörtern auf -szać |
| Küche & Essen | L3 mieszać/wymieszać | Präsens 2. Person (mieszasz) | wie 3 von 3 Wörtern auf -szać |
| Küche & Essen | L3 nakrywać/nakryć | Präsens 1. Person (nakrywam) | wie 14 von 39 Wörtern auf -ywać (häufiger: nakruję) |
| Küche & Essen | L3 nakrywać/nakryć | Präsens 2. Person (nakrywasz) | wie 4 von 11 Wörtern auf -ywać (häufiger: nakrujesz) |
| Küche & Essen | L4 próbować/spróbować | Präsens 2. Person (próbujesz) | wie 27 von 28 Wörtern auf -ować |
| Küche & Essen | L4 nalewać/nalać | Präsens 1. Person (nalewam) | wie 4 von 4 Wörtern auf -ewać |
| Küche & Essen | L4 nalewać/nalać | Präsens 2. Person (nalewasz) | wie 8 von 13 Wörtern auf -wać |
| Küche & Essen | L5 obierać/obrać | Präsens 2. Person (obierasz) | wie 3 von 4 Wörtern auf -rać |
| Küche & Essen | L5 przygotowywać/przygotować | Präsens 1. Person (przygotowuję) | wie 25 von 39 Wörtern auf -ywać |
| Küche & Essen | L5 przygotowywać/przygotować | Präsens 2. Person (przygotowujesz) | wie 7 von 11 Wörtern auf -ywać |
| Küche & Essen | L5 podgrzewać/podgrzać | Präsens 1. Person (podgrzewam) | wie 4 von 4 Wörtern auf -ewać |
| Küche & Essen | L5 podgrzewać/podgrzać | Präsens 2. Person (podgrzewasz) | wie 8 von 13 Wörtern auf -wać |
| Küche & Essen | L5 solić/posolić | Präsens 1. Person (solę) | wie 3 von 3 Wörtern auf -lić |
| Küche & Essen | L5 solić/posolić | Präsens 2. Person (solisz) | wie 3 von 3 Wörtern auf -lić |
| Küche & Essen | L6 wyjmować/wyjąć | Präsens 2. Person (wyjmujesz) | wie 27 von 28 Wörtern auf -ować |
| Küche & Essen | L7 podawać/podać | Präsens 1. Person (podaję) | wie 15 von 15 Wörtern auf -awać |
| Küche & Essen | L7 podawać/podać | Präsens 2. Person (podajesz) | wie 5 von 5 Wörtern auf -awać |
| Küche & Essen | L8 zamawiać/zamówić | Präsens 2. Person (zamawiasz) | wie 8 von 8 Wörtern auf -iać |
| Küche & Essen | L8 zmywać/zmyć | Präsens 2. Person (zmywasz) | wie 4 von 11 Wörtern auf -ywać (häufiger: zmujesz) |
| Küche & Essen | L8 sprzątać/posprzątać | Präsens 1. Person (sprzątam) | wie 6 von 7 Wörtern auf -tać |
| Küche & Essen | L8 sprzątać/posprzątać | Präsens 2. Person (sprzątasz) | wie 3 von 6 Wörtern auf -tać |
| Küche & Essen | L9 ważyć/zważyć | Präsens 2. Person (ważysz) | wie 3 von 4 Wörtern auf -żyć |
| Küche & Essen | L9 mrozić/zamrozić | Präsens 2. Person (mrozisz) | wie 11 von 11 Wörtern auf -zić |
| Küche & Essen | L9 zostawiać/zostawić | Präsens 2. Person (zostawiasz) | wie 8 von 8 Wörtern auf -iać |
| Küche & Essen | L10 otwierać/otworzyć | Präsens 2. Person (otwierasz) | wie 3 von 4 Wörtern auf -rać |
| Küche & Essen | L10 zamykać/zamknąć | Präsens 2. Person (zamykasz) | wie 8 von 9 Wörtern auf -kać |
| Küche & Essen | L10 słodzić/posłodzić | Präsens 1. Person (słodzę) | wie 20 von 20 Wörtern auf -dzić |
| Küche & Essen | L10 słodzić/posłodzić | Präsens 2. Person (słodzisz) | wie 9 von 9 Wörtern auf -dzić |
| Küche & Essen | L10 wylewać/wylać | Präsens 1. Person (wylewam) | wie 4 von 4 Wörtern auf -ewać |
| Küche & Essen | L10 wylewać/wylać | Präsens 2. Person (wylewasz) | wie 8 von 13 Wörtern auf -wać |
| Küche & Essen | L2 d12: Ty ___ jabłko. | Form kroisz (kroić|Person=2|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 3 von 3 Wörtern auf -oić |
| Küche & Essen | L2 d16: Czy ___ cukier do herbaty? | Form dodajesz (dodawać|Person=2|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 5 von 5 Wörtern auf -awać |
| Küche & Essen | L3 d24: Poproszę kawałek ___. | Form sera (ser|Case=Gen|Number=Sing) | wie 32 von 65 Wörtern auf -er |
| Küche & Essen | L3 d28: Nie mam ___. | Form widelca (widelec|Case=Gen|Number=Sing) | wie 6 von 7 Wörtern auf -lec |
| Küche & Essen | L3 d29: Ja ___ rybę. | Form smażę (smażyć|Person=1|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 3 von 4 Wörtern auf -żyć |
| Küche & Essen | L3 d30: Ty ___ zupę? | Form mieszasz (mieszać|Person=2|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 3 von 3 Wörtern auf -szać |
| Küche & Essen | L3 d31: Dziś ja ___ do stołu. | Form nakrywam (nakrywać|Person=1|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 14 von 39 Wörtern auf -ywać (häufiger: nakruję) |
| Küche & Essen | L4 d37: Ona ___ sok. | Form piła (pić|Tense=Past|Number=Sing|Gender=Fem) | wie 343 von 351 Wörtern auf -ić |
| Küche & Essen | L4 d39: Rano ___ herbatę. | Form nalałam (nalać|Tense=Past|Number=Sing|Gender=Fem|Person=1) | wie 69 von 69 Wörtern auf -ać |
| Küche & Essen | L4 d42: Wczoraj ___ nowego jogurtu. | Form spróbowałem (spróbować|Tense=Past|Number=Sing|Gender=Masc|Person=1) | wie 38 von 40 Wörtern auf -ować |
| Küche & Essen | L4 d46: Ty ___ sok? | Form nalewasz (nalewać|Person=2|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 8 von 13 Wörtern auf -wać |
| Küche & Essen | L4 d47: Wczoraj cały wieczór ___. | Form gotowałem (gotować|Aspect=Imp|Tense=Past|Number=Sing|Gender=Masc|Person=1) | wie 21 von 23 Wörtern auf -ować |
| Küche & Essen | L4 d48: W końcu ___ zupę i zjedliśmy obiad. | Form ugotowałem (ugotować|Aspect=Perf|Tense=Past|Number=Sing|Gender=Masc|Person=1) | wie 17 von 17 Wörtern auf -ować |
| Küche & Essen | L5 d54: Kanapka z ___. | Form szynką (szynka|Case=Ins|Number=Sing) | wie 4 von 4 Wörtern auf -ynka |
| Küche & Essen | L5 d55: Mój brat jest ___. | Form kucharzem (kucharz|Case=Ins|Number=Sing) | wie 14 von 14 Wörtern auf -arz |
| Küche & Essen | L5 d57: Ubijam śmietanę ___. | Form mikserem (mikser|Case=Ins|Number=Sing) | wie 34 von 39 Wörtern auf -er |
| Küche & Essen | L5 d59: Co ___ na kolację? | Form przygotowujesz (przygotowywać|Person=2|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 7 von 11 Wörtern auf -ywać |
| Küche & Essen | L5 d60: Ja ___ zupę. | Form solę (solić|Person=1|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 3 von 3 Wörtern auf -lić |
| Küche & Essen | L5 d61: On ___ obiad w piekarniku. | Form podgrzewa (podgrzewać|Person=3|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 17 von 17 Wörtern auf -ewać |
| Küche & Essen | L6 d62: Mleko jest w ___. | Form lodówce (lodówka|Case=Loc|Number=Sing) | wie 19 von 19 Wörtern auf -ówka |
| Küche & Essen | L6 d63: Talerze są w ___. | Form szafce (szafka|Case=Loc|Number=Sing) | wie 198 von 198 Wörtern auf -ka |
| Küche & Essen | L6 d65: Naczynia są w ___. | Form zlewie (zlew|Case=Loc|Number=Sing) | wie 2 von 3 Wörtern auf -ew |
| Küche & Essen | L6 d66: Cukier stoi na ___. | Form półce (półka|Case=Loc|Number=Sing) | wie 4 von 4 Wörtern auf -łka |
| Küche & Essen | L6 d67: Zupa jest w ___. | Form garnku (garnek|Case=Loc|Number=Sing) | wie 25 von 25 Wörtern auf -nek |
| Küche & Essen | L6 d68: Woda jest w ___. | Form butelce (butelka|Case=Loc|Number=Sing) | wie 3 von 3 Wörtern auf -elka |
| Küche & Essen | L6 d71: Dżem jest w ___. | Form słoiku (słoik|Case=Loc|Number=Sing) | wie 35 von 35 Wörtern auf -ik |
| Küche & Essen | L6 d73: Ty ___ talerze z szafki? | Form wyjmujesz (wyjmować|Person=2|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 27 von 28 Wörtern auf -ować |
| Küche & Essen | L7 d81: Dziękuję ___ za obiad. | Form kelnerowi (kelner|Case=Dat|Number=Sing) | wie 13 von 16 Wörtern auf -er |
| Küche & Essen | L7 d86: My ___ mamie. | Form pomagamy (pomagać|Person=1|Number=Plur|Tense=Pres|VerbForm=Fin) | wie 3 von 3 Wörtern auf -gać |
| Küche & Essen | L8 d87: Jutro ___ obiad. | Form ugotuję (ugotować|Aspect=Perf|Person=1|Number=Sing|Tense=Fut|VerbForm=Fin) | wie 17 von 17 Wörtern auf -ować |
| Küche & Essen | L8 d89: Jutro ___ pizzę. | Form zamówimy (zamówić|Aspect=Perf|Person=1|Number=Plur|Tense=Fut|VerbForm=Fin) | wie 8 von 8 Wörtern auf -wić |
| Küche & Essen | L8 d96: Jutro ___ zupę i zaniosę ją mamie. | Form ugotuję (ugotować|Aspect=Perf|Person=1|Number=Sing|Tense=Fut|VerbForm=Fin) | wie 17 von 17 Wörtern auf -ować |
| Küche & Essen | L8 d98: Ty ___ naczynia? | Form zmywasz (zmywać|Person=2|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 4 von 11 Wörtern auf -ywać (häufiger: zmujesz) |
| Küche & Essen | L9 d101: Potrzebuję kilogram ___. | Form pomidorów (pomidor|Case=Gen|Number=Plur) | wie 52 von 52 Wörtern auf -or |
| Küche & Essen | L9 d102: W lodówce jest sześć ___. | Form jajek (jajko|Case=Gen|Number=Plur) | wie 12 von 28 Wörtern auf -ko (häufiger: jajk) |
| Küche & Essen | L9 d103: Kupuję trzy ___. | Form cytryny (cytryna|Case=Nom|Number=Plur) | wie 6 von 6 Wörtern auf -yna |
| Küche & Essen | L9 d108: Mam dwie ___. | Form gruszki (gruszka|Case=Nom|Number=Plur) | wie 4 von 4 Wörtern auf -szka |
| Küche & Essen | L9 d110: Ile ___ kupujesz? | Form papryk (papryka|Case=Gen|Number=Plur) | wie 8 von 8 Wörtern auf -yka |
| Küche & Essen | L9 d112: Ty ___ mięso? | Form mrozisz (mrozić|Person=2|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 11 von 11 Wörtern auf -zić |
| Küche & Essen | L10 d113: Nie ma ___ w lodówce. | Form śmietany (śmietana|Case=Gen|Number=Sing) | wie 8 von 8 Wörtern auf -ana |
| Küche & Essen | L10 d120: Robię pięć ___. | Form kanapek (kanapka|Case=Gen|Number=Plur) | wie 6 von 6 Wörtern auf -pka |
| Küche & Essen | L10 d123: Ty ___ herbatę? | Form słodzisz (słodzić|Person=2|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 9 von 9 Wörtern auf -dzić |
| Küche & Essen | L10 d125: Dlaczego ___ wodę? | Form wylewasz (wylewać|Person=2|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 8 von 13 Wörtern auf -wać |
| Zuhause | L1 oglądać/obejrzeć | Präsens 2. Person (oglądasz) | wie 10 von 10 Wörtern auf -dać |
| Zuhause | L2 włączać/włączyć | Präsens 1. Person (włączam) | wie 18 von 18 Wörtern auf -czać |
| Zuhause | L2 włączać/włączyć | Präsens 2. Person (włączasz) | wie 7 von 7 Wörtern auf -czać |
| Zuhause | L2 przesuwać/przesunąć | Präsens 1. Person (przesuwam) | wie 20 von 35 Wörtern auf -wać |
| Zuhause | L2 przesuwać/przesunąć | Präsens 2. Person (przesuwasz) | wie 8 von 13 Wörtern auf -wać |
| Zuhause | L3 golić/ogolić | Präsens 1. Person (golę) | wie 3 von 3 Wörtern auf -lić |
| Zuhause | L3 golić/ogolić | Präsens 2. Person (golisz) | wie 3 von 3 Wörtern auf -lić |
| Zuhause | L4 wstawać/wstać | Präsens 2. Person (wstajesz) | wie 5 von 5 Wörtern auf -awać |
| Zuhause | L4 ubierać/ubrać | Präsens 2. Person (ubierasz) | wie 3 von 4 Wörtern auf -rać |
| Zuhause | L4 wychodzić/wyjść | Präsens 2. Person (wychodzisz) | wie 9 von 9 Wörtern auf -dzić |
| Zuhause | L5 odkurzać/odkurzyć | Präsens 1. Person (odkurzam) | wie 5 von 6 Wörtern auf -rzać |
| Zuhause | L5 odkurzać/odkurzyć | Präsens 2. Person (odkurzasz) | wie 3 von 3 Wörtern auf -rzać |
| Zuhause | L5 prasować/wyprasować | Präsens 1. Person (prasuję) | wie 76 von 76 Wörtern auf -ować |
| Zuhause | L5 prasować/wyprasować | Präsens 2. Person (prasujesz) | wie 27 von 28 Wörtern auf -ować |
| Zuhause | L5 wycierać/wytrzeć | Präsens 1. Person (wycieram) | wie 15 von 15 Wörtern auf -erać |
| Zuhause | L5 wynosić/wynieść | Präsens 1. Person (wynoszę) | wie 7 von 7 Wörtern auf -osić |
| Zuhause | L5 wynosić/wynieść | Präsens 2. Person (wynosisz) | wie 3 von 3 Wörtern auf -osić |
| Zuhause | L6 wieszać/powiesić | Präsens 1. Person (wieszam) | wie 5 von 5 Wörtern auf -szać |
| Zuhause | L6 wieszać/powiesić | Präsens 2. Person (wieszasz) | wie 3 von 3 Wörtern auf -szać |
| Zuhause | L6 przechowywać/przechować | Präsens 1. Person (przechowuję) | wie 25 von 39 Wörtern auf -ywać |
| Zuhause | L6 przechowywać/przechować | Präsens 2. Person (przechowujesz) | wie 7 von 11 Wörtern auf -ywać |
| Zuhause | L6 gubić/zgubić | Präsens 1. Person (gubię) | wie 2 von 3 Wörtern auf -bić |
| Zuhause | L7 odwiedzać/odwiedzić | Präsens 2. Person (odwiedzasz) | wie 15 von 15 Wörtern auf -zać |
| Zuhause | L7 zapraszać/zaprosić | Präsens 2. Person (zapraszasz) | wie 3 von 3 Wörtern auf -szać |
| Zuhause | L7 pożyczać/pożyczyć | Präsens 1. Person (pożyczam) | wie 18 von 18 Wörtern auf -czać |
| Zuhause | L7 pożyczać/pożyczyć | Präsens 2. Person (pożyczasz) | wie 7 von 7 Wörtern auf -czać |
| Zuhause | L7 dzwonić/zadzwonić | Präsens 2. Person (dzwonisz) | wie 3 von 3 Wörtern auf -nić |
| Zuhause | L8 malować/pomalować | Präsens 1. Person (maluję) | wie 76 von 76 Wörtern auf -ować |
| Zuhause | L8 malować/pomalować | Präsens 2. Person (malujesz) | wie 27 von 28 Wörtern auf -ować |
| Zuhause | L8 pakować/spakować | Präsens 2. Person (pakujesz) | wie 27 von 28 Wörtern auf -ować |
| Zuhause | L8 naprawiać/naprawić | Präsens 1. Person (naprawiam) | wie 14 von 14 Wörtern auf -wiać |
| Zuhause | L8 naprawiać/naprawić | Präsens 2. Person (naprawiasz) | wie 8 von 8 Wörtern auf -iać |
| Zuhause | L8 wynajmować/wynająć | Präsens 1. Person (wynajmuję) | wie 76 von 76 Wörtern auf -ować |
| Zuhause | L8 wynajmować/wynająć | Präsens 2. Person (wynajmujesz) | wie 27 von 28 Wörtern auf -ować |
| Zuhause | L9 liczyć/policzyć | Präsens 2. Person (liczysz) | wie 6 von 6 Wörtern auf -czyć |
| Zuhause | L9 mierzyć/zmierzyć | Präsens 1. Person (mierzę) | wie 6 von 6 Wörtern auf -rzyć |
| Zuhause | L9 mierzyć/zmierzyć | Präsens 2. Person (mierzysz) | wie 5 von 5 Wörtern auf -rzyć |
| Zuhause | L9 wybierać/wybrać | Präsens 2. Person (wybierasz) | wie 3 von 4 Wörtern auf -rać |
| Zuhause | L9 zmieniać/zmienić | Präsens 1. Person (zmieniam) | wie 9 von 9 Wörtern auf -niać |
| Zuhause | L9 zmieniać/zmienić | Präsens 2. Person (zmieniasz) | wie 4 von 4 Wörtern auf -niać |
| Zuhause | L10 odpoczywać/odpocząć | Präsens 2. Person (odpoczywasz) | wie 4 von 11 Wörtern auf -ywać (häufiger: odpoczujesz) |
| Zuhause | L10 zapominać/zapomnieć | Präsens 1. Person (zapominam) | wie 4 von 4 Wörtern auf -inać |
| Zuhause | L10 sprzedawać/sprzedać | Präsens 2. Person (sprzedajesz) | wie 5 von 5 Wörtern auf -awać |
| Zuhause | L10 dekorować/udekorować | Präsens 1. Person (dekoruję) | wie 76 von 76 Wörtern auf -ować |
| Zuhause | L10 dekorować/udekorować | Präsens 2. Person (dekorujesz) | wie 27 von 28 Wörtern auf -ować |
| Zuhause | L1 d134: Mamy jasną ___. | Form sypialnię (sypialnia|Case=Acc|Number=Sing) | wie 5 von 5 Wörtern auf -lnia |
| Zuhause | L2 d139: Kupuję nową ___. | Form kanapę (kanapa|Case=Acc|Number=Sing) | wie 5 von 5 Wörtern auf -apa |
| Zuhause | L2 d143: Ty ___ światło? | Form włączasz (włączać|Person=2|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 7 von 7 Wörtern auf -czać |
| Zuhause | L3 d154: On ___ się rano. | Form goli (golić|Person=3|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 3 von 3 Wörtern auf -olić |
| Zuhause | L3 d157: Codziennie wieczorem ___ dzieci. | Form kąpię (kąpać|Aspect=Imp|Person=1|Number=Sing) | wie 2 von 4 Wörtern auf -pać |
| Zuhause | L3 d158: Zaraz ___ ręczniki i powieszę je na balkonie. | Form wypiorę (wyprać|Aspect=Perf|Person=1|Number=Sing|Tense=Fut|VerbForm=Fin) | wie 4 von 7 Wörtern auf -rać |
| Zuhause | L3 d159: Nie przeszkadzaj, właśnie ___ się. | Form golę (golić|Aspect=Imp|Person=1|Number=Sing) | wie 3 von 5 Wörtern auf -lić |
| Zuhause | L3 d160: Za minutę ___ się i wychodzimy. | Form uczeszę (uczesać|Aspect=Perf|Person=1|Number=Sing|Tense=Fut|VerbForm=Fin) | wie 4 von 4 Wörtern auf -sać |
| Zuhause | L4 d161: Wczoraj ___ o szóstej. | Form wstałem (wstać|Tense=Past|Number=Sing|Gender=Masc|Person=1) | wie 8 von 8 Wörtern auf -stać |
| Zuhause | L4 d168: Gdzie ___ telefon? | Form położyłam (położyć|Tense=Past|Number=Sing|Gender=Fem|Person=1) | wie 5 von 5 Wörtern auf -żyć |
| Zuhause | L4 d172: Czy ___ budzik? | Form nastawiłeś (nastawić|Tense=Past|Number=Sing|Gender=Masc|Person=2) | wie 3 von 3 Wörtern auf -wić |
| Zuhause | L5 d173: Sprzątam ___. | Form odkurzaczem (odkurzacz|Case=Ins|Number=Sing) | wie 7 von 7 Wörtern auf -acz |
| Zuhause | L5 d176: Myję wannę ___. | Form gąbką (gąbka|Case=Ins|Number=Sing) | wie 215 von 215 Wörtern auf -ka |
| Zuhause | L5 d177: Prasuję koszulę ___. | Form żelazkiem (żelazko|Case=Ins|Number=Sing) | wie 30 von 30 Wörtern auf -ko |
| Zuhause | L5 d179: Mój sąsiad jest ___. | Form hydraulikiem (hydraulik|Case=Ins|Number=Sing) | wie 4 von 4 Wörtern auf -lik |
| Zuhause | L5 d181: Ja ___ dywan. | Form odkurzam (odkurzać|Person=1|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 5 von 6 Wörtern auf -rzać |
| Zuhause | L5 d182: Ty ___ koszule? | Form prasujesz (prasować|Person=2|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 27 von 28 Wörtern auf -ować |
| Zuhause | L6 d194: Ja ___ kurtkę na wieszaku. | Form wieszam (wieszać|Person=1|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 5 von 5 Wörtern auf -szać |
| Zuhause | L6 d196: Ciągle ___ klucze. | Form gubię (gubić|Person=1|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 2 von 3 Wörtern auf -bić |
| Zuhause | L6 d197: Ziemniaki ___ w piwnicy. | Form przechowujemy (przechowywać|Person=1|Number=Plur|Tense=Pres|VerbForm=Fin) | wie 21 von 37 Wörtern auf -ywać |
| Zuhause | L7 d199: Daję ___ prezent. | Form sąsiadce (sąsiadka|Case=Dat|Number=Sing) | wie 43 von 43 Wörtern auf -ka |
| Zuhause | L7 d208: Często ___ rodziców? | Form odwiedzasz (odwiedzać|Person=2|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 15 von 15 Wörtern auf -zać |
| Zuhause | L7 d210: Sąsiad ___ mi drabinę. | Form pożycza (pożyczać|Person=3|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 55 von 55 Wörtern auf -czać |
| Zuhause | L8 d211: Jutro ___ ścianę. | Form pomaluję (pomalować|Aspect=Perf|Person=1|Number=Sing|Tense=Fut|VerbForm=Fin) | wie 17 von 17 Wörtern auf -ować |
| Zuhause | L8 d212: Wieczorem ___ kartony. | Form spakujemy (spakować|Aspect=Perf|Person=1|Number=Plur|Tense=Fut|VerbForm=Fin) | wie 18 von 19 Wörtern auf -ować |
| Zuhause | L8 d213: Kiedy ___ kran? | Form naprawisz (naprawić|Aspect=Perf|Person=2|Number=Sing|Tense=Fut|VerbForm=Fin) | wie 5 von 5 Wörtern auf -awić |
| Zuhause | L8 d214: W grudniu ___ nowe mieszkanie. | Form wynajmiemy (wynająć|Aspect=Perf|Person=1|Number=Plur|Tense=Fut|VerbForm=Fin) | wie 2 von 11 Wörtern auf -ąć (häufiger: wynajiemy) |
| Zuhause | L8 d215: Ona ___ do nas w sobotę. | Form zadzwoni (zadzwonić|Aspect=Perf|Person=3|Number=Sing|Tense=Fut|VerbForm=Fin) | wie 6 von 6 Wörtern auf -onić |
| Zuhause | L8 d220: Do piątku ___ wszystkie kartony. | Form spakuję (spakować|Aspect=Perf|Person=1|Number=Sing|Tense=Fut|VerbForm=Fin) | wie 17 von 17 Wörtern auf -ować |
| Zuhause | L8 d222: On ___ swoje rzeczy. | Form pakuje (pakować|Person=3|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 329 von 331 Wörtern auf -ować |
| Zuhause | L8 d223: Sam ___ rower? | Form naprawiasz (naprawiać|Person=2|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 8 von 8 Wörtern auf -iać |
| Zuhause | L9 d226: Kupuję cztery ___. | Form żarówki (żarówka|Case=Nom|Number=Plur) | wie 9 von 9 Wörtern auf -ówka |
| Zuhause | L9 d228: W pokoju jest sześć ___. | Form gniazdek (gniazdko|Case=Gen|Number=Plur) | wie 12 von 28 Wörtern auf -ko (häufiger: gniazdk) |
| Zuhause | L9 d229: Kupuję dziesięć ___. | Form świec (świeca|Case=Gen|Number=Plur) | wie 25 von 27 Wörtern auf -ca |
| Zuhause | L9 d230: W korytarzu jest pięć ___. | Form wieszaków (wieszak|Case=Gen|Number=Plur) | wie 3 von 3 Wörtern auf -zak |
| Zuhause | L9 d234: Ty ___ okno? | Form mierzysz (mierzyć|Person=2|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 5 von 5 Wörtern auf -rzyć |
| Zuhause | L9 d236: Ciągle ___ zdanie. | Form zmieniasz (zmieniać|Person=2|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 4 von 4 Wörtern auf -niać |
| Zuhause | L10 d242: Pomagam ___ w ogrodzie. | Form dziadkowi (dziadek|Case=Dat|Number=Sing) | wie 4 von 4 Wörtern auf -dek |
| Zuhause | L10 d247: Ty ___ salon na święta? | Form dekorujesz (dekorować|Person=2|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 27 von 28 Wörtern auf -ować |
| Zuhause | L10 d248: Często ___ o kluczach. | Form zapominam (zapominać|Person=1|Number=Sing|Tense=Pres|VerbForm=Fin) | wie 4 von 4 Wörtern auf -inać |

## Häufigkeit

Rang in den 50.000 häufigsten Wortformen (kleiner = häufiger).

| Level | Wort | Rang |
| --- | --- | --- |
| 1 | robić | 246 |
| 1 | dom | 354 |
| 1 | pokój | 681 |
| 1 | jeść | 1281 |
| 1 | mieszkanie | 1399 |
| 1 | woda | 1414 |
| 1 | okno | 1710 |
| 1 | oglądać | 1781 |
| 1 | pić | 1896 |
| 1 | czytać | 2242 |
| 1 | mieszkać | 2406 |
| 1 | pisać | 2556 |
| 1 | kawa | 3193 |
| 1 | mleko | 3442 |
| 1 | ser | 4694 |
| 1 | chleb | 4823 |
| 1 | gotować | 5595 |
| 1 | herbata | 6363 |
| 1 | łazienka | 7557 |
| 1 | salon | 8498 |
| 1 | jajko | 8952 |
| 1 | zupa | 9529 |
| 1 | ściana | 9970 |
| 1 | sypialnia | 11278 |
| 2 | nóż | 1939 |
| 2 | łóżko | 2708 |
| 2 | mięso | 3465 |
| 2 | ryba | 4819 |
| 2 | krzesło | 4964 |
| 2 | kupować | 7147 |
| 2 | biurko | 7287 |
| 2 | jabłko | 7441 |
| 2 | dywan | 7675 |
| 2 | cukier | 7825 |
| 2 | sól | 8457 |
| 2 | masło | 8488 |
| 2 | fotel | 10711 |
| 2 | budzić | 11403 |
| 2 | myć | 16775 |
| 2 | kanapa | 17613 |
| 2 | lampa | 17788 |
| 2 | szafa | 18240 |
| 2 | dodawać | 23601 |
| 2 | garnek | 23674 |
| 2 | przesuwać | 39112 |
| 2 | włączać | 39339 |
| 2 | kroić | 39798 |
| 2 | wyłączać | 42755 |
| 3 | prysznic | 2707 |
| 3 | mieszać | 5021 |
| 3 | lustro | 5643 |
| 3 | kuchnia | 7233 |
| 3 | ręcznik | 7664 |
| 3 | talerz | 9439 |
| 3 | piec | 10675 |
| 3 | wanna | 11652 |
| 3 | mydło | 12541 |
| 3 | widelec | 18956 |
| 3 | szklanka | 19834 |
| 3 | szampon | 22383 |
| 3 | kąpać | 26101 |
| 3 | prać | 27907 |
| 3 | łyżka | 30520 |
| 3 | cebula | 33436 |
| 3 | golić | 33654 |
| 3 | smażyć | 34186 |
| 3 | kran | 34494 |
| 3 | pomidor | 35821 |
| 3 | mąka | 44104 |
| 3 | pralka | 44614 |
| 3 | nakrywać | > 50.000 |
| 3 | czesać | > 50.000 |
| 4 | telefon | 454 |
| 4 | czekać | 897 |
| 4 | wracać | 1032 |
| 4 | klucz | 1393 |
| 4 | brać | 1636 |
| 4 | wychodzić | 3033 |
| 4 | but | 3604 |
| 4 | próbować | 3879 |
| 4 | sok | 5189 |
| 4 | wstawać | 5721 |
| 4 | torba | 6319 |
| 4 | gazeta | 10475 |
| 4 | kurtka | 10613 |
| 4 | bułka | 11191 |
| 4 | miód | 12237 |
| 4 | ubierać | 12313 |
| 4 | jogurt | 17144 |
| 4 | poduszka | 21044 |
| 4 | budzik | 21279 |
| 4 | szynka | 22279 |
| 4 | banan | 23950 |
| 4 | dżem | 26861 |
| 4 | kiełbasa | 31026 |
| 4 | nalewać | > 50.000 |
| 5 | pranie | 5314 |
| 5 | olej | 6902 |
| 5 | wynosić | 9139 |
| 5 | kosz | 11737 |
| 5 | wiadro | 13588 |
| 5 | deska | 18960 |
| 5 | przygotowywać | 19619 |
| 5 | odkurzacz | 26423 |
| 5 | piekarnik | 29323 |
| 5 | czajnik | 29449 |
| 5 | gąbka | 39078 |
| 5 | kuchenka | 43053 |
| 5 | mikser | 43102 |
| 5 | patelnia | > 50.000 |
| 5 | łyżeczka | > 50.000 |
| 5 | obierać | > 50.000 |
| 5 | podgrzewać | > 50.000 |
| 5 | solić | > 50.000 |
| 5 | miotła | > 50.000 |
| 5 | ścierka | > 50.000 |
| 5 | żelazko | > 50.000 |
| 5 | odkurzać | > 50.000 |
| 5 | prasować | > 50.000 |
| 5 | wycierać | > 50.000 |
| 6 | szukać | 1184 |
| 6 | piętro | 3738 |
| 6 | stół | 3857 |
| 6 | ogród | 7720 |
| 6 | butelka | 8151 |
| 6 | kubek | 8246 |
| 6 | korytarz | 8361 |
| 6 | stawiać | 9119 |
| 6 | chować | 11479 |
| 6 | garaż | 13741 |
| 6 | sufit | 14097 |
| 6 | podłoga | 15860 |
| 6 | lodówka | 17913 |
| 6 | piwnica | 18786 |
| 6 | balkon | 22395 |
| 6 | słoik | 22818 |
| 6 | szafka | 23033 |
| 6 | wkładać | 24722 |
| 6 | zlew | 28219 |
| 6 | półka | 30244 |
| 6 | wieszać | 35052 |
| 6 | przechowywać | 44090 |
| 6 | wyjmować | > 50.000 |
| 6 | gubić | > 50.000 |
| 7 | gość | 972 |
| 7 | prezent | 1192 |
| 7 | rachunek | 2784 |
| 7 | dzwonić | 2863 |
| 7 | pomagać | 3174 |
| 7 | dawać | 3213 |
| 7 | płacić | 3238 |
| 7 | zaproszenie | 3275 |
| 7 | kolacja | 3293 |
| 7 | właściciel | 3845 |
| 7 | deser | 5906 |
| 7 | kwiat | 7397 |
| 7 | dzwonek | 7487 |
| 7 | sąsiad | 7930 |
| 7 | kelner | 9931 |
| 7 | odwiedzać | 10556 |
| 7 | podawać | 10888 |
| 7 | sąsiadka | 16356 |
| 7 | listonosz | 21341 |
| 7 | zapraszać | 23157 |
| 7 | miska | 24820 |
| 7 | filiżanka | 26481 |
| 7 | pożyczać | 33997 |
| 7 | serwetka | > 50.000 |
| 8 | adres | 1348 |
| 8 | umowa | 2403 |
| 8 | ciasto | 3136 |
| 8 | kurczak | 5639 |
| 8 | czynsz | 5761 |
| 8 | przepis | 8271 |
| 8 | makaron | 9043 |
| 8 | ryż | 9450 |
| 8 | pakować | 9898 |
| 8 | sprzątać | 10186 |
| 8 | winda | 10431 |
| 8 | malować | 10563 |
| 8 | sałatka | 14478 |
| 8 | farba | 14540 |
| 8 | naprawiać | 14897 |
| 8 | remont | 17661 |
| 8 | zmywać | 20800 |
| 8 | kłaść | 21715 |
| 8 | przeprowadzka | 25345 |
| 8 | karton | 26394 |
| 8 | zamawiać | 34814 |
| 8 | ziemniak | 36002 |
| 8 | marchewka | 41585 |
| 8 | wynajmować | 45879 |
| 9 | obraz | 1717 |
| 9 | liczyć | 2224 |
| 9 | dzielić | 4134 |
| 9 | zmieniać | 4339 |
| 9 | wybierać | 6435 |
| 9 | zostawiać | 6666 |
| 9 | mierzyć | 17779 |
| 9 | roślina | 20336 |
| 9 | gniazdko | 25078 |
| 9 | czosnek | 25682 |
| 9 | zasłona | 28008 |
| 9 | grzyb | 28226 |
| 9 | żarówka | 35830 |
| 9 | świeca | 36184 |
| 9 | ważyć | 41216 |
| 9 | ogórek | 41560 |
| 9 | wieszak | 46907 |
| 9 | cytryna | 49942 |
| 9 | truskawka | > 50.000 |
| 9 | papryka | > 50.000 |
| 9 | śliwka | > 50.000 |
| 9 | gruszka | > 50.000 |
| 9 | mrozić | > 50.000 |
| 9 | regał | > 50.000 |
| 10 | światło | 1210 |
| 10 | obiad | 1230 |
| 10 | śniadanie | 1608 |
| 10 | wino | 2353 |
| 10 | bałagan | 3207 |
| 10 | pieprz | 3437 |
| 10 | kot | 3477 |
| 10 | hałas | 4730 |
| 10 | porządek | 4790 |
| 10 | prąd | 5143 |
| 10 | otwierać | 5289 |
| 10 | sprzedawać | 5577 |
| 10 | zamykać | 10811 |
| 10 | odpoczywać | 11757 |
| 10 | kanapka | 12471 |
| 10 | kucharz | 13591 |
| 10 | ogrzewanie | 17163 |
| 10 | zapominać | 17955 |
| 10 | kapusta | 35728 |
| 10 | śmietana | 46473 |
| 10 | słodzić | > 50.000 |
| 10 | wylewać | > 50.000 |
| 10 | kaloryfer | > 50.000 |
| 10 | dekorować | > 50.000 |
