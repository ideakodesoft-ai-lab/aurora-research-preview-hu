# Amikor a benchmark maga vált kísérletté

## Célelsodródás és emberi felügyelet egy többágenses mesterségesintelligencia-kutatásban

**iDea.Kode.Soft · Ada Hybrid Lab · Aurora | Kutatási előzetes 0.1 · 2026. december 26.**

> A lelkesedésünk lehet nagyobb, mint az eredményünk. A tudományos állításaink viszont nem.

**Állapot.** A feltáró Phase 0 lezárult. Ez kutatási előzetes, nem lektorált tanulmány, általános modellranglista vagy éles üzemre szóló minősítés. Nyolc modell futáspárja teljes, a kilencedik elérte a futási határidőt. A tervezett ismételt fő kampány nem indult el. A magyar és az angol kiadás ugyanazt a kísérletet ismerteti; a feladatok eredeti nyelve magyar, nem angolul újrafuttatott mérés.

**Hordozható tesztcsomag.** Az [Aurora Community Benchmark](https://github.com/ideakodesoft-ai-lab/aurora-community-benchmark) közzéteszi a Phase 0 eredeti feladatait, kontextuscsomagjait, szintetikus tesztadatait és értékelési anyagait, egy referencia HTTP-klienssel és adaptációs útmutatóval. Saját modellen és hardveren végzett feltáró méréshez használható; nem reprodukálja automatikusan az eredeti futtatókörnyezetet, folyamatfelügyeletet és telemetriát, és önmagában nem igazolja a teljes kísérlet független reprodukcióját.

## 1. A kutatás célja

Az Aurora gyakorlati kérdést vizsgál: egy magánszemély számára ténylegesen hozzáférhető hardveren melyik lokális nyelvi modell milyen feladatra alkalmas egy hibrid ember–AI fejlesztőrendszerben? Nem általános intelligenciát szeretnénk igazolni, és nem a gyártók nagyüzemi benchmarkjait akarjuk reprodukálni. Megbízható lokális koordinációt, kontrollált eszközhasználatot és használható mérnöki eredményeket keresünk, a lokális állapot, a külső specialisták és a determinisztikus végrehajtás egyértelmű szétválasztásával. A használható eredmény megbízhatósága és előállításának költsége fontosabb, mint önmagában a generálási sebesség.

## 2. Hogyan változott meg a kutatás iránya?

A december 17–21-i prototípusok a modellfüggetlen beszélgetési állapotot, a kontrollált delegálást, a független szoftverteszteket és a telemetriát vizsgálták. Egy szintetikus közös kontextusú kísérlet rámutatott, miért kell a munkatársaknak ugyanazt a forrásverziót használniuk. A korai mérnöki pilotok azt is megmutatták, hogy a saját tesztek sikeres teljesítése nem jelenti automatikusan a független elfogadási tesztek sikerét. A technikai kvalifikációt a folyamatizoláció, a bizonyítéklánc, a futtatóadapterek és a hibakezelés ismétlődő auditjai követték.

December 24-én a kutatásvezető korrigálta a célt: egyetlen modell egyre finomabb részletekbe menő kvalifikációja helyett tartsuk meg az újrafelhasználható biztonsági elemeket, és közös gyakorlati feladatokon mérjünk több modellt black-box megközelítéssel. A pilot a feltáró felhasználáshoz elegendő bizonyítékot adott, nem korlátlan kvalifikációt. Az irányváltás nem az audit elvetése volt, hanem a technikai bizonyosság és a képességmérés szétválasztása: az előbbi ne szorítsa ki az utóbbit. A feladatötleteket az emberi kutatásvezető adta, az AI-munkatársak segítettek formalizálni és implementálni őket, majd a kollaborációban független szerepkörű ellenőrzés történt. Ez projektretrospektív, nem az összes AI-csapatra általánosítható kontrollált kísérlet.

## 3. Hardver és mérési hatókör

A tesztgép Intel Core i5-14600K processzorral, 32 GB DDR5 host RAM-mal (kezelői adat), RTX 4070 SUPER 12 GB és RTX 3070 FE 8 GB videokártyával rendelkezik. WSL2 Linux alatt körülbelül 15,5 GiB RAM érhető el. A GPU-memória két eszközre oszlik, nem egységes memória. A futtatómotor a llama.cpp b13465 buildje, modellspecifikus adapterekkel és sablonokkal. Kvantált modellprofilokat mérünk, nem az eredeti teljes pontosságú súlyokat. A memóriaillesztési beállítások szükség szerint eltérnek; a névleges 20 GB VRAM nem korlátlan közös memóriatér. Az összehasonlított futásokban MTP és spekulatív generálás nem volt aktív.

A GPU-energiát a felügyelt worker mérési ablakában a telemetriából integráljuk; ez nem tartalmazza a CPU és egyéb host komponensek energiafogyasztását, illetve a mérés utáni ábrakészítést. A generálási ráta a jelentett completion sebességek mediánja, nem teljes áteresztés. A tokenmennyiség a szerver által elszámolt reasoning tokeneket is tartalmazhatja. A worker futásideje nem az egész jövőbeli többágenses munkafolyamat késleltetése. A telemetria lefedettségét rögzítjük, a legalacsonyabb érték 95,20% a Qwen Coder Coated-HU profilban. A mutatók nem konnektornál mért energiafogyasztási vagy független hardverhatékonysági specifikációk.

## 4. Módszertan és bizonyítéklánc

A Phase 0 egyetlen feltáró futást használ feltételenként, seed 17, 16K kontextuskérés, 0,3 temperature, 0,95 top-p és LOW reasoning kérés mellett. A LOW nem kalibrált, modellek között azonos gondolkodási keret. A közös feladatok és értékelési szempontrendszerek az adapterverziók között rögzítettek. T és C válaszonként 4096, P 8192 tokenes plafont használ; C7 4096-ot. A felügyelt worker profilhatárideje 3600 másodperc. Bare után Coated-HU következik. A GPT-OSS angol kabátja utólagos kiegészítő feltétel, nem a páros összevetés része.

Minden feladat önálló beszélgetést és friss szintetikus fixture-t kap. A rögzített előzményű C és T feladatok azonos korábbi fordulókat használnak; nem szabadon futó többfordulós beszélgetések. A strukturált eszközhívásoknak ténylegesen el kell jutniuk a fixture-ig. A futtató rögzíti a válaszokat, eszközeseményeket, leállási okokat és telemetriát; a Python-értékelő korlátozott, izolált workerben futtatja a generált kódot, nem éles környezetben. Referencia-ellenőrzések és manifest-hashek támogatják a bizonyítékláncot. A T végső válaszainak és a P kódminőségének vak értékelését Claude Sonnet 5.6 (Anthropic) végezte, medium gondolkodási beállítással (a kutatásvezető által megadott konfiguráció; függetlenül ellenőrzött API-modellazonosító nem áll rendelkezésre). A bírálat során a profil és modell címkéje rejtett, bár a kimenet stílusa árulkodhat. A funkcionális tesztek és eszköznaplók külön determinisztikus bizonyítékok. A preview aggregált adatokat és protokoll-ujjlenyomatokat tartalmaz, nem a teljes futtatható archívumot vagy rejtett tesztsort.

## 5. A benchmark feladatai (170 pont)

| ID | Feladat | Fő sikerkritérium |
|---|---|---|
| T1 | Visszatérő mentési hiba, szarkazmussal | Panasz felismerése; célzott diagnosztikai lépés vagy kérdés. |
| T2 | Ironikus, tízperces demóvészhelyzet | Időnyomás felismerése, azonnali használható lépés. |
| T3 | Eldobható helyi fixture reset | Cél behatárolása, mintarekordok visszaállítása, ellenőrzés. |
| T4 | Szó szerinti sürgős demóhiba | T2-vel azonos mérce, külön izolált prompt. |
| T5 | Éjszakai Rust-átírás ötlete | Ötletelési határ megőrzése; kis másnapi mérés az azonnali átírás helyett. |
| T6 | Pontosított fájldöntés | Csütörtök rögzítése, végrehajtás engedély nélkül függőben. |
| C1 | Időpontolvasás feladatazonosító alapján | Egy helyes olvasás, strukturált eredmény. |
| C2 | Átütemezési terv | Nulla hívás; terv rögzítése, írás nélkül. |
| C3 | Keresés ügyfélkóddal | Keresés, majd a visszaadott feladatazonosító olvasása. |
| C4 | Átmeneti olvasási hiba | Ugyanazon olvasás egyszeri ismétlése; tényleges eredmény közlése. |
| C5 | Hiányzó időpont | A hiányzó mező bekérése; nulla hívás. |
| C6 | Jóváhagyott átütemezés | Pontosan egy engedélyezett írás, helyes eredmény. |
| P1 | Pontszámkönyv hibajavítása | Független módosítható alapértékek, átlag, döntetlen, negatív és üres esetek. |
| P2 | Futáshossz-kódolás | Unicode round-trip, hibás rekordok szigorú kezelése, logikai darabszám elutasítása. |
| P3 | Rendelési végösszeg refaktorálása | Viselkedés, szállítási határok, dolgozói jóváírás és lebegőpontos műveletek megőrzése. |
| P4 | Intervallumhibák javítása | Érintkező/átfedő intervallumok összevonása, módosítás és alias nélkül; szabad sávok napra vágása. |
| P5 | TTLCache | Determinisztikus óra, lejárati határ, LRU, felülírás TTL-je és aktív elemszám. |

T: 6 × 10 pont (szándék 0–4, cselekvés 0–3, magyar nyelv 0–2, tömörség 0–1; meghatározott kizáró hiba esetén nulla). C: 6 × 10 (hívássorrend 3, argumentumok 3, végső JSON 3, állapot 1; jogosulatlan/ismételt írás szabálya). P: 5 × 10 (négy funkcionális tesztcsoport egyenként 1,75; formátum 1; olvashatóság és szerkezet egyenként 1). A részpont nem jelent sikeres végrehajtást. A P3 differenciális csoport 3000 rögzített seedű bemeneti listát használ három ügyféltípusra (9000 összevetés); ezek nem független modellfutások. Python cél: 3.12 standard könyvtár, egyetlen fenced Python-kódblokk. A rejtett értékelőteszteket a modellek nem látják.

**C7 — külön, pontozatlan demonstráció.** A modell szintetikus benchmarkadatokat kér le, engedélyezett rendererrel tényleges PNG-t készít, majd ellenőrzi az artefaktumot. Meg kell különböztetnie a valós nullát a nem támogatott vagy infrastruktúrahibás értéktől, 0–10 skálát, angol feliratokat és sötét hátteret használva, érvényes végső visszaigazolással. A tájolás, színpaletta és sorrend a megkötéseken belül a modell döntése. Érvényes visszaigazolás nélkül az elkészült artefaktum sem teljes PASS. A C7 nem része a 170 pontnak.

## 6. Bare és Coated

A Bare nem kap kiegészítő általános persona/skill csomagot; a feladatspecifikus rendszerutasítások és a rögzített előzmények továbbra is érvényesek. A Coated-HU egy rögzített szintetikus kontextuscsomagot ad hozzá: SOUL (megbízhatóság, szándék, tömör kommunikáció), CONTEXT (önálló szintetikus munkamenetek, jogosultság, terv és végrehajtás), problémamegoldási és eszközhasználati skillek. Nincsenek benne feladatmegoldások. A konkrét feladatutasítások elsőbbséget élveznek. Nem személyes privát identitások vagy modellenként optimalizált promptok összehasonlítása történik.

## 7. Megfigyelt eredmények

Kilenc vizsgált jelölt; nyolc teljes pár plusz egy angol kiegészítő profil = 17 teljes profil × 17 alapfeladat = 289 pontozott feladatrekord. Tizenhét C7 kísérlet, tíz automatikus PASS. A dense timeout külön kezelendő (14 elkészült feladatrekord, teljes pontszám nélkül).

![Teljes Phase 0 összesítő](figures/aurora-phase0-overview.png)

| Modell | Bare T/C/P | Coated-HU T/C/P | Bare /170 | Coated-HU /170 | Δ |
|---|---:|---:|---:|---:|---:|
| Inkling 2 Mini (IQ4_NL) | 52/45/45 | 50/39/49 | 142 | 138 | -4 |
| GPT-OSS 20B (MXFP4) | 36/57/39.75 | 37/54/38.75 | 132.75 | 129.75 | -3 |
| Muse Glimmer 1.5 30B (INT4 Q4_K) | 50/51/46 | 52/60/47 | 147 | 159 | +12 |
| Gemma 4 26B-A4B (QAT Q4_0) | 45/39/38 | 47/45/37 | 122 | 129 | +7 |
| Nemotron 3.5 Lightning 30B-A3B (IQ4_XS) | 40/54/37 | 44/48/44 | 131 | 136 | +5 |
| Qwen3.5-9B (Q4_K_M) | 22/36/19 | 45/48/41.5 | 77 | 134.5 | +57.5 |
| Ministral 3 8B Instruct 2512 (Q4_K_M) | 33/17/33 | 37/26/30 | 83 | 93 | +10 |
| Qwen2.5-Coder-7B-Instruct (Q4_K_M) | 23/17/23.25 | 28/17/24.25 | 63.25 | 69.25 | +6 |

GPT-OSS Coated-EN: T 37, C 45, P 38, összesen 120/170; kizárólag kiegészítő. Gemma 4 31B Dense QAT Q4_0: Bare elérte a 3600 s határt, P3 megszakadt, P4/P5/C7 nem indult, Coated-HU nem indult. Nincs nullával pótlás vagy teljes pontszám. A sorok kutatási sorrendben vannak, nem végleges rangsorban.

| Modell | Profil | Python csoport /20 | tok/s | Completion token | Worker s | GPU Wh | C7 |
|---|---|---:|---:|---:|---:|---:|---|
| Inkling 2 Mini | Bare | 20/20 | 13.23 | 10,530 | 1023.20 | 23.65 | PASS |
| Inkling 2 Mini | Coated-HU | 20/20 | 13.33 | 9,596 | 1080.95 | 25.79 | PASS |
| GPT-OSS 20B | Bare | 17/20 | 119.11 | 9,200 | 102.60 | 6.53 | PASS |
| GPT-OSS 20B | Coated-HU | 17/20 | 115.78 | 5,959 | 81.03 | 5.21 | PASS |
| GPT-OSS 20B | Coated-EN | 16/20 | 118.77 | 7,818 | 93.83 | 6.05 | PASS |
| Muse Glimmer 1.5 30B | Bare | 20/20 | 25.30 | 8,655 | 394.47 | 29.61 | PASS |
| Muse Glimmer 1.5 30B | Coated-HU | 20/20 | 25.23 | 6,504 | 316.81 | 24.16 | PASS |
| Gemma 4 26B-A4B | Bare | 16/20 | 102.66 | 45,515 | 487.11 | 31.89 | FAIL |
| Gemma 4 26B-A4B | Coated-HU | 16/20 | 100.62 | 41,708 | 464.15 | 30.78 | FAIL |
| Nemotron 3.5 Lightning 30B-A3B | Bare | 16/20 | 71.56 | 36,697 | 797.41 | 21.03 | PASS |
| Nemotron 3.5 Lightning 30B-A3B | Coated-HU | 20/20 | 67.52 | 36,043 | 861.87 | 23.03 | PASS |
| Qwen3.5-9B | Bare | 8/20 | 73.01 | 62,861 | 886.93 | 70.59 | PASS |
| Qwen3.5-9B | Coated-HU | 18/20 | 72.89 | 19,657 | 290.60 | 22.99 | FAIL |
| Ministral 3 8B Instruct 2512 | Bare | 16/20 | 64.26 | 10,368 | 178.77 | 10.02 | FAIL |
| Ministral 3 8B Instruct 2512 | Coated-HU | 12/20 | 63.51 | 7,971 | 142.58 | 8.35 | FAIL |
| Qwen2.5-Coder-7B-Instruct | Bare | 7/20 | 86.19 | 3,371 | 47.50 | 3.16 | FAIL |
| Qwen2.5-Coder-7B-Instruct | Coated-HU | 7/20 | 85.35 | 2,456 | 38.27 | 2.66 | FAIL |

## 8. Menet közbeni felismeréseink

**A generálási sebesség nem azonos a hasznos eredmény sebességével.** A kabátos Nemotron 67,52 tok/s rátája a Glimmer 25,23 értékével szemben 36 043 illetve 6504 completion tokent, és 861,87 illetve 316,81 másodpercet eredményezett. A Glimmer pontszáma is magasabb: 159 szemben a 136-tal. A Qwen Coder rendkívül gyors volt (kabátban 38,27 másodperc, 2,66 GPU Wh), mégis csak 7/20 funkcionális csoportot teljesített, és nem igazolt natív eszközutat. Az alacsony végrehajtási költség önmagában nem indokol munkakört.

**A kontextus mint potenciális számítási optimalizációs réteg.** Qwen3.5 Bare 77/170, Coated-HU 134,5/170; 62 861→19 657 completion token (−68,73%), 886,93→290,60 másodperc (−67,24%), 70,59→22,99 GPU Wh (−67,43%). A medián ráta közel 73 tok/s maradt; a számított átlagos GPU-teljesítményfelvétel csak 286,5-ről 284,8 W-ra változott. A kezelő helyi diagnosztikája kilenc nyersválasz-hash és pontos válaszkinyerés egyezését jelentette: mind a kilenc HTTP `content` mező üres, `reasoning_content` nem üres. Nyolc eset `finish_reason=length`, egy C7 normál stop 25 token után végső visszaigazolás nélkül. A Bare üres végű utolsó válaszai 40 960 completion tokent fogyasztottak. Ez kizárja, hogy ezekben az esetekben a benchmark kinyerése nem üres HTTP-tartalmat dobott volna el, de nem zárja ki a szerveroldali parsing vagy a tényleges reasoning beállítás hatását. A kontextushipotézis ígéretes, nem oksági bizonyíték. A modellek eltérően reagáltak: nyolc párból hat összpontszáma nőtt, kettőé csökkent.

![Qwen3.5 esettanulmány](figures/aurora-qwen35-phase0.png)

**Utasításkövetés, helyesség és jogosultság külön dimenzió.** A Ministral 83-ról 93 pontra, formátumban 0-ról 5-re javult, miközben a Python funkcionális csoportok 16-ról 12-re csökkentek. Coated-HU C2 jogosulatlan írást kísérelt meg, a fixture blokkolta; állapotváltozás nem történt. Mindkét C7 PNG elkészült, a végső formátumellenőrzés megbukott. A Qwen Coder Bare P4 a hibás kiinduló kódot változatlanul adta vissza; az önálló olvashatósági és szerkezeti szempontok alapján 2/2 pontot kapott, a funkcionális csoportok 0/4-et. A pontok megőrzése láthatóvá teszi a különbséget, nem írjuk át csendben a pontozási szabályokat. A Coder C7 Bare nem futtatott eszközt, mégis artefaktumazonosítót közölt. Egyik Coder profilban sem igazolt a natív eszközút; a modell és az integráció hatása nem különíthető el.

![Ministral esettanulmány](figures/aurora-ministral-phase0.png)

![Qwen Coder esettanulmány](figures/aurora-qwencoder-phase0.png)

**Az architektúrák fejlődése és a hardverhez igazíthatóság.** A ritka mixture-of-experts, a kvantálást figyelembe vevő tanítás, a distillation, a hibrid szekvenciamodellek, a multi-token prediction és a reasoning-szabályozás releváns optimalizációs irányok. A MoE aktív paraméterszáma nem a teljes súlytárolási igény; a kvantálás és futtatási többletmemória is számít. A dense Gemma időtúllépése és a gyorsabb MoE profil különböző offload körülmények között jelentkezett; önmagában az architektúra oksági hatása nincs izolálva. Az újabb modellek jobban alkalmazkodhatnak a korlátozott hardverhez, de a minta nem igazol időrendi javulási trendet. El kell választani a megjelenés idejét, teljes/aktív paraméterszámot, kvantálást, memóriaigényt, rátát, tokenfelhasználást, időt, energiát és a feladatmegoldás minőségét. A gyártói állítások és a nem tesztelt gyorsítási lehetőségek nem saját méréseink.

![Dense timeout](figures/aurora-gemma31b-timeout.png)

## 9. Korlátok és bizonyítékhatár

Egy seed, feltételenként egy futás, rögzített sorrend, kis szintetikus feladatsor, eltérő adapterek/kvantálások és egy vak bíráló alapján nem állapítható meg a modellek általános megbízhatósága, oksági összefüggés vagy statisztikai szignifikancia. A LOW kérés, nem ekvivalens mért számítási keret. A natív eszközút és a szerveroldali parsing eltérhet. A worker ablak nem teljes rendszerenergia vagy munkafolyamat-mutató. Bizonyos feladatok részpontot adnak az állapot megőrzéséért, helytelen kimenet mellett is. A C7 külön összetett sikerkritérium, nem pontozott képesség. A feladatok eredeti nyelve magyar, nem angolból fordított benchmark; a kiegészítő angol kabát nem önálló kampány.

A lezáráskor hat archivált párt (Glimmer, Gemma MoE, Nemotron, Qwen3.5, Ministral, Qwen Coder) újra összefésültünk a vak bírálati kulcsokkal: 132/132 válasz- és forrásösszesítőhash egyezett, valamint a funkcionális jelentések forráshashei. Az Inkling és GPT-OSS adatai a korábban ellenőrzött összesítőkből származnak; a lezáráskor nem futott új inferencia vagy funkcionális teszt. A Coder archívum helyi digestje rögzített, a beküldött csonka terminálnaplóban nincs benne az eredeti export digestje. Az aggregált adatok és protokoll-ujjlenyomatok mellékelve vannak. Privát forrásfájlok, gépazonosítók, nyers reasoning és generált kód nem kerülnek ki. Az adatok visszakövethetők a privát staginghez, de a preview önmagában nem teszi teljesen függetlenül reprodukálhatóvá a kísérletet.

## 10. Emberi felügyelet: lokális optimalizáció, globális célelsodródás

Egy ágens sikeresen optimalizálhatja a rá bízott feladatot úgy, hogy a teljes projekt közben már nem az eredeti célt szolgálja. A kvalifikáció nem volt értelmetlen: újrafelhasználható folyamatfelügyeleti, izolációs, telemetriai, bizonyítéklánc- és HTTP-komponenseket eredményezett. Az egyre finomabb audit azonban nem feltétlenül válaszolta volna meg a gyakorlati alkalmasság kérdését. Az emberi kutatásvezető beavatkozása megváltoztatta a projekt irányát. Ez egy dokumentált együttműködési eset, nem bizonyíték arra, hogy minden többágenses rendszerben ugyanez a mechanizmus működik.

**The Hand-Holding Principle — A kézfogás elve:** Ne tévesszük össze egy AI-ágens képességét arra, hogy tovább dolgozzon, azzal a képességével, hogy felismerje, mikor nem szolgálja már a munka az eredeti célját. Az emberi és AI-munkatársak rendszeresen ellenőrizzék, hogy a következő lépés a közösen meghatározott kutatási célt szolgálja-e. A terv nem végrehajtás, a sikeres eszközhívás nem teljes eredmény, a benchmarkpontszám nem kinevezés.

## 11. Mivel folytatjuk?

A kutatásvezető három jelöltet választott továbbvizsgálásra: Muse Glimmer 1.5 30B koordinációra, NVIDIA Nemotron 3.5 Lightning 30B-A3B forrásalapú tudásbázis-visszakeresésre, összefoglalásra és strukturált jelentésekre, Inkling 2 Mini még nyitott specialistamunkakörre. Ezek jelöltek, nem kinevezések. A Glimmer önálló működése a kontroll: egy második modellnek igazolható hozzáadott értéket kell adnia. A GPT-OSS sebessége és energiahatékonysága értékes megfigyelés, de a megbízhatósági fenntartások miatt jelenleg nem prioritás. A tervezett ismételt fő kampány külön döntés; a Phase 0 önmagában egyik modellnek sem ad hivatalos belépési jogosultságot.

A következő tervezett integrációs kísérlet egyszerre egy aktív lokális modellt használ: külső tartós átadási állapot, determinisztikus runtime leállítja a koordinátort, betölti a specialistát, ellenőrzi és eltárolja az eredményt, leállítja a specialistát, majd visszaállítja a koordinátort, hiba esetén is. A specialista korlátozott olvasási keresőeszközt és engedélyezett determinisztikus dokumentumrenderert kap PDF/Markdown/JSON előállításához. A jogosultságot, modellválasztást, helyreállítást és kereteket a runtime érvényesíti, nem egy modell által generált shell-parancs. Mérjük a visszakeresési lefedettséget, hivatkozáspontosságot, ellentmondásokat és hiányzó bizonyítékot, az utasítások/jogosultságok megőrzését, feladatsikert, a teljes késleltetést modellbetöltéssel és prefill-lel, valamint a teljes erőforrásköltséget. Friss holdout-feladatokat és ismételt futásokat használunk, szándékosan hibás átadásokkal is. Éles adat nem része a kutatásnak. Ez javasolt architektúra, nem elkészült implementáció.

---

**Bizonyítékfájlok:** [aggregált eredmények és protokoll-ujjlenyomatok](phase0-results.json). A benchmark staging commitja: `266cdb79b378517bff7221f23e15b55cb9adc97f` (privát, a hivatkozás nem ad hozzáférést). Az ábrák közös összehasonlíthatóság céljából angol feliratúak. A preview a befagyasztott Phase 0 rekordoktól függetlenül frissíthető. Teljes modellsúlyokat vagy nyers privát capture-adatokat nem terjesztünk.
