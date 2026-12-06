# Specifikation – Serbiska-appen

## Syfte
Lära sig tillräckligt med serbiska för att prata med pojkvännens familj och vänner, med **5–10 minuter per dag**.

## Användare
- Svensktalande nybörjare. Kan redan det kyrilliska alfabetet.
- Använder appen på telefonen, utvecklar den på datorn.

## Didaktiska principer
Inspirerat av Duolingo och modern språkdidaktik:
- **Spaced repetition:** ord repeteras precis innan du glömmer dem (SM-2-algoritmen).
- **Aktiv återkallning:** du försöker minnas själv innan svaret visas.
- **Ord i sammanhang:** nya ord övas direkt i meningar.
- **Chunks:** vanliga fraser lärs som helheter (*drago mi je*), grammatik förklaras kort när den dyker upp.
- **Behovsstyrt innehåll:** teman från verkliga situationer: hälsningar, familj, mat, fester.
- **Korta dagliga pass och direkt feedback.** Svit (🔥) som motivation.

## Idag: stigen
- Idag-sidan är en slingrande stig med en rund knapp per lektion, indelad i nivåer. Sidan öppnas vid din lektion: tidigare lektioner ligger uppåt, kommande nedåt.
- Tassavtryck längs en mjuk kurva binder ihop knapparna inom en nivå, en tass per 30 pixlar fritt avstånd och med lika stora mellanrum. Mellan nivåer finns inga tassar. Tassarna går växelvis på varsin sida och pekar dit stigen går. Tassarna fram till din lektion är grå och 20 procentenheter mörkare (ljusare i mörkt läge) än tassarna framåt. En igelkott står vid din lektion, på den trånga sidan när den ryms där, med en stillsam tomgångsanimation: kroppen andas mjukt upp och ner och ögat blinkar ibland.
- **Lägen:** gjord (grön, du har gjort ett pass), överhoppad (streckad ring), din lektion (större och rosa), kommande (dämpad).
- Pass startas med knappen vid din lektion på stigen. Igelkotten står på den sida av din lektion där stigen inte fortsätter neråt (ryms den inte där, på andra sidan). Knappen står snett under lektionen och igelkotten, med ungefär samma avstånd till båda (16 pixlar, som mellan en lektion och närmaste tass), utan att täcka stigen, lektionerna, igelkotten eller nivårubriken. Står lektionen nära kanten och stigen går mellan dem väljs närmaste lediga plats under igelkotten.
- **Byta flik under ett pass:** passet ligger kvar. Idag tar dig tillbaka till steget du var på (hade du svarat ångras svaret och steget visas som nytt). Trycker du på Idag medan du gör passet frågar appen "Vill du avbryta övningen?". Ja → stigen, Nej → du stannar kvar. Svar du redan gett i ett avbrutet pass sparas. Under passet är Idag markerad (Träna för träningspass).

## Flikar
Flikarna ligger alltid längst ner på skärmen, på alla sidor, och visas som ikoner:
- **Två tassavtryck:** Idag.
- **Ek:** Träna.
- **Förstoringsglas:** Navigering.
- **Krona:** Framsteg.

Raden överst ligger kvar när du scrollar. Bredvid rubriken Serbiska står 🦔 med din lektion, 🔥 med antal dagar i rad och 🍃 med antal ord du kan: ord vars senaste betyg är Lätt eller Bra, och ❤️ med antal ord du kan stava: ord vars senaste betyg i skrivövningen är Lätt eller Bra. Varje gång ❤️ når ett nytt hundratal (100, 200, 300 …) visas ett firande: igelkotten gör en kullerbytta, hjärtan regnar över skärmen och det står *Svaka čast!*. Högsta firade hundratalet sparas i `progress.milestones.spelled`, så att varje fest bara visas en gång. När ett ord kommer in i 🍃 eller ❤️ flyger ett litet löv eller hjärta från knappen du tryckte på upp till räknaren, som studsar till. Minskningar animeras inte, och med minskad rörelse på telefonen studsar bara räknaren. Ett tryck öppnar ett fönster med mer information:
- Fönstren har två lika stora knappar längst ner: 🦔 Visa på stigen, 🔥 Se framsteg, 🍃 och ❤️ Träna, var och en bredvid Stäng.
- **🦔:** lektionen du är på, dess tema, var på nivån du är, hur många som är kvar på nivån, avklarade och överhoppade lektioner, och en knapp till stigen.
- **🔥:** om du gjort ett pass idag, de senaste sju dagarna, längsta sviten och antal dagar du pluggat.
- **🍃:** antal ord i Lätt, Bra och Svårt, hur många ord som ska repeteras nu och listan med orden du kan.
- **❤️:** antal ord i skrivövningen med senaste betyg Lätt, Bra, Svårt och fel, och listan med orden du kan stava.

## Lektionssidor
- Tryck på en lektion för att se orden och meningarna.
- **Gjord eller överhoppad:** Repetera lektionen ger flervalsfrågor, läsning och Bygg meningen. Din plats ändras inte. Efter passet tar Till stigen dig tillbaka till samma ställe på stigen som när du lämnade den. Ett repetitionspass räknas i grafen och sviten, och en överhoppad lektion blir gjord.
- **Kommande:** titta. Orden räknas inte som sedda.
- **Markera som gjord** finns på alla lektioner som inte är gjorda. Du anger Svårt, Bra eller Lätt för varje ord, och orden kommer sedan med i repetitionerna. Lektionen blir gjord utan att du gör passet. Det ger ingen svit och räknas inte som pass. Är det din lektion går du vidare, annars ändras inte din plats. Efter ett pass hoppar appen över lektioner som redan är gjorda.

## Träna
- Fliken **Träna** har runda knappar i fem grupper: Extralektioner, Ämnen, Högtider, Grammatik och Småord. **Högtider** (Julen, Påsk, Slava) har orden och meningarna för varje högtid och visas året om. Extralektioner har tre knappar: Svåra ord, Lektioner och Skriv ord.
- **Skriv ord** (✏️) är ett pass med bara skrivuppgifter (svenska → serbiska), högst 8 ord. Orden är de du förstår (senaste betyg Lätt eller Bra) men inte redan gett Lätt i skrivövningen, bara stigens ord från lektioner före din lektion samt onsdagsorden. Ord du aldrig skrivit kommer först, sedan ord där skrivschemat säger att det är dags. Ringen visar hur stor andel av orden du förstår som du också kan stava. Betygen räknas i ❤️ och aktivt ordförråd. Kategorierna finns i `data/categories.json` och pekar på ord och meningar med id, så att de inte ändras när lektionerna flyttas. Alla ord finns i en kategori. De nya orden från lektionsomgörningen är indelade efter lektionstema, med siffror under Siffror, färger under Väder och färger och pronomen under Jag, du och mitt.
- Ringarna har samma ljusa bakgrund inuti som korten. **Ringen** visar hur stor andel av kategorins ord du kan (Lätt eller Bra). Vid en kategori som bara har meningar visar ringen meningar du byggt rätt. Vid Svåra ord visar ringen andelen betygsatta ord som inte är svåra.
- **Alla ord** i en kategori kan övas, även från lektioner du inte nått. Ord du aldrig sett presenteras innan frågan. Undantag: **Svåra ord** består bara av ord du senast gav Kunde inte eller Svårt, och bara stigens ord från lektioner före din lektion samt onsdagsorden. Ringen visar andelen av de orden du betygsatt som inte är svåra.
- **Lektioner** (🎓) övar ord och meningar från onsdagslektionerna med en serbisktalande lärare. De ligger i `data/tutor.json`, utanför stigen, och fylls på allt eftersom. Ord som redan finns i appen pekas ut med `refs` och delar betyg med samma ord på stigen. Ringen visar andelen av orden du kan. Utan ord står det "Inga ord än" och knappen går inte att trycka på. Orden får betyg som andra ord och räknas i 🍃, ❤️, cirklarna, Ditt ordförråd, Din utveckling och Svåra ord. Ord du kan (Lätt eller Bra) kommer med i skrivövningen i dagens pass, men nya ord från lektionerna läggs inte in i passet och flyttar dig inte på stigen.
- Ett pass är upp till 8 flervalsfrågor och 3 Bygg meningen, ord du inte kan först. Kategorier med bara meningar ger upp till 8 Bygg meningen.
- Betygen sparas som vanligt och passet räknas i sviten. Din plats på stigen ändras inte, och lektioner längre fram förblir kommande även om du tränat på deras ord.

## Nivå klar
När sista lektionen på en nivå blir gjord visas ett fönster där igelkotten gör en kullerbytta, med knappen **Nästa nivå** som tar dig tillbaka till stigen. Överhoppade lektioner räknas inte som gjorda, så hela nivån måste vara gjord.

## Grammatik
- Varje ord och mening pekar själv på de förklaringar som gäller just den (fältet `grammar`). Tipset med 💡 är vanlig text och går inte att trycka på. Förklaringarna öppnas genom att trycka på orden i en mening (grammatik per ord). Saknas tips visas ingen 💡-rad. Det finns ingen separat grammatikknapp. *Danas* har ingen, och *Idem kući* visar verbens ändelser, oregelbundna verb och *kući*.
- På lektionssidan har varje ord och mening sitt eget tips, och orden i meningarna går att trycka på.
- Den öppnar ett fönster med kort förklaring och exempel. Innehållet finns i `data/grammar.json`.
- Serbiska står i kursiv när den blandas med svenska, både här och i tipsen vid ord och meningar. I datafilerna märks den `*så här*`.

## Dagens pass (~5–10 min)
Överst i varje pass står en liten rad med vad du gör: *Lektion 17 · tema*, *Repetition · Lektion 3 · tema*, *Repetition · Nivå 2*, eller namnet på övningen under Träna (Svåra ord, Lektioner, Skriv ord, kategorin).

1. **Repetition – 3 till 15 ord** från tidigare pass, bara ord från lektioner före din lektion på stigen (inte ord du övat på längre fram under Träna). Samma gäller skrivuppgifterna i passet. Ord från onsdagslektionerna skrivs under Träna → Skriv ord. Antalet växer med hur många ord som behöver befästas: överhoppade ord du inte övat på, och ord du senast gav "Kan inte" eller "Svår" (ett extra ord per 4 sådana, högst 15). Bara ord som är dags att repetera (förfallna) kommer med, de mest försenade först. Svåra ord kommer alltså när de är dags och inte i varje pass, och passet fylls inte ut med ord som inte är dags än. Kan inte gör ordet förfallet direkt, så det kommer i nästa pass. Visa ordet → betygsätt direkt med Kan inte, Svår, Bra eller Lätt → svaret visas → Nästa.
   - **Lätt:** ord du senast gav Lätt kommer inte tillbaka i repetitionen, bara i skrivövningen.
   - **Repetition i mening:** ord du senast gav Kan inte, Svår eller Bra repeteras i en mening där ordet finns med (samma stavning, eller en böjd form med ordet som grundform, som *kafu* för *kafa*). Meningen väljs slumpvis bland lektioner du kommit till, och ordet är markerat. Visa översättning → översättningen och "Ordet: *kafa* = kaffe" visas → betygsätt ordet. Hittas ingen mening (17 av 500 ord, mest verb i jag-form som *moram*) blir det ett vanligt ordkort.
   - **Skriv på serbiska:** ord du kan (senaste betyg Bra eller Lätt när du översätter till svenska) får ett eget skrivschema, skilt från att känna igen ordet. Du ser svenskan och skriver serbiskan, med knappar för *č ć š ž đ*. Skrivuppgifter som det är dags för kommer först, sedan högst 3 ord per pass som skrivs för första gången, i lektionernas ordning. Högst 6 skrivuppgifter per pass, och de räknas in i gränsen på 15 repetitioner. Ett ord som ska skrivas visas inte samma pass från serbiska till svenska.
   - **Rättning:** stor bokstav och skiljetecken räknas inte. Saknade *č ć š ž đ* godkänns men stavningen visas. Former i noten (*Man:*, *Artigt:*, *Även:*) och ord med samma svenska betydelse godkänns. Ekavisk form godkänns med en kommentar. En bokstav fel i ett ord på minst 5 bokstäver räknas som Svår. Annars räknas det som Kan inte och ordet kommer tillbaka senare i passet. Kvinnliga former och neutrum i noten (*Kvinnligt:*, *Neutrum:*) godkänns också, eftersom svenskan inte visar genus: *crvena* godkänns för röd. Ja/nej-frågor godkänns i båda formerna, *Da li imaš brata?* och *Imaš li brata?* (med biti: *da li si* = *jesi li*). Det gäller också när du skriver meningar i Bygg meningen. Ord med flera former (*mene / me*) godkänns med en form, båda, eller båda i omvänd ordning. Är svaret rätt men inte det efterfrågade ordet (ett annat ord med samma betydelse, en annan form eller bara en av formerna) står en kommentar om vad som efterfrågades, t.ex. *Här efterfrågades malo više, men još malo går också.*
   - **Omtag i slutet av passet:** ett ord du inte kunde (fel svar eller Kan inte) kommer tillbaka en gång sist i passet. Då frågar appen inte efter betyg igen: betyget du gav första gången står kvar. Repetitionen visar bara *Visa svaret* och *Nästa*, och flervalsfrågan och skrivövningen säger *Nu satt det!* eller visar rätt svar, följt av *Fortsätt*.
2. **Nya ord – alla ord (4–8)** i lektionen du är på. Ord du redan sett presenteras inte igen men testas. Lektionerna är byggda kring en situation. Har lektionen fler än 5 ord blir det två repetitioner färre per extra ord, men minst 3. Meningarna i passet är ungefär hälften så många som orden (minst 3, högst 5) och väljs så att de tillsammans täcker så många av lektionens ord som möjligt. Blir något ord ändå utan mening tas fler meningar med, högst 6, så att alla lektionens ord syns i en mening. Efter passet går appen till nästa lektion. Orden testas i blandad ordning, men det ord som visades sist testas aldrig först.
   - Presentation: ordet, kyrilliska, översättning, tips.
   - Flervalsfråga: "Vad betyder ordet?" (4 alternativ). De fel svaren väljs bland ord som liknar rätt svar i stavning, tema, kategori eller ordtyp, med lite slump. Rätt → grön bock i blank 3D-stil på svaret (längst till höger, sticker upp lite ovanför fältet) och "Hur lätt var det?" i samma stil som rubriken, sedan Svår/Bra/Lätt. Fel → rött kryss på det valda svaret, rätt svar blir grönt, texten "Inte riktigt – ordet kommer tillbaka strax." i rubrikstil. Räknas som "Kan inte" och frågan kommer tillbaka sist.
3. **Meningar – 3 till 6 meningar** med lektionens ord.
   - Läs och förstå: serbisk mening → "Visa översättning" + grammatiktips.
   - **Grammatik per ord:** när översättningen visas blir orden i meningen prickstreckade. Trycker du på ett ord (eller ord som hör ihop, som *je prošao*) öppnas ett fönster med betydelsen, en tabell med form, ordboksform och genus, ett tips och de grammatikregler som gäller just den delen. Formen har vardagliga namn med en mening om när den används och fackordet sist: grundform (nominativ), objektform (ackusativ), av-form (genitiv), till-form (dativ), plats-form (lokativ), med-form (instrumental), tilltalsform (vokativ); en/flera för singular/plural; nutid, dåtid, framtid, uppmaning och att-form för verb. Oböjliga ord visar "Form: ändras aldrig". Det fungerar också i lektionsfönstret. Delarna står i fältet `parts` i `sentences.json`, för alla 500 meningar. Ord som saknar del slås upp i ordlistan, och ord som inte finns någonstans går inte att trycka på.
   - Bygg meningen: svensk översättning visas, tryck på serbiska ordbrickor i rätt ordning (meningar med minst 2 ord). Varje ord har en tom rad och skiljetecknen står redan på plats. Brickorna saknar skiljetecken och första ordet har liten bokstav, så att de inte avslöjar ordningen. En mening kan ha flera rätta ordföljder (fältet `alt`). Efter Kontrollera blir brickorna vanlig text: meningen du byggde, i en ruta som är grön med bock eller röd med kryss. Vid fel visas rätt ordning under, och orden i den går att trycka på för grammatiken, som i Läs och förstå.
   - Skrivövningen visar på samma sätt grön bock eller rött kryss på fältet, och texten under står i rubrikstil.
4. **Klart:** sammanfattning och svit.

**Tillbaka** (←) står först bland knapparna. Har du svarat på steget visar den samma kort utan svar och ångrar svaret. Annars visar den förra övningen och ångrar svaren sedan dess. Svaret och översättningen tar plats redan innan de visas, och meningskortet har en fast minsta höjd, så att knapparna står still.

Ord som får "Kunde inte" visas igen senare i samma pass (en gång) och först i kön nästa pass.
När alla lektioner är klara visas bara repetition och slumpade meningar, tills nya lektioner läggs till.

## Navigering
- En nivå är 7 lektioner. Med 168 lektioner blir det 24 hela nivåer. Nivåerna kan ha olika många ord, eftersom lektionerna har 4–8 ord.
- **Version 4 (2026-12-06):** från lektion 17 kommer viktiga vardagslektioner varannan lektion: Länder (17), När du inte förstår (19), Närmaste familjen (23), Någon och ingen (25), Småprat (27), Bra fraser (29), Beskriva (31) och Bara och redan (33). Två nya lektioner: **Hos familjen** (21: *žao mi je, toalet, sviđa mi se, treba mi*) och **Små ord** (35: *od, do, o, prije, poslije*). Dåtiden ligger i lektion 50–52, Påsk 132, Julen 135 och Slava 137. Sparade pass räknas om (`CURRICULUM_VERSION` 4), och din plats blir den första lektionen som inte är gjord, så inflyttade lektioner före din plats tas först.
- **Lektionsordningen (version 2, 2026-11-26):** alla ord är indelade efter situation, med kärnord tidigt (*ti, sam/je, i, moj/tvoj, on/ona* redan i lektion 1–5) och sedan hemma, ute, och sist samtal och kultur. Sparade framsteg konverteras en gång (`progress.curriculum`): gamla pass finns kvar för sviten och grafen men pekar inte på någon lektion, nya lektioner där alla ord redan är sedda räknas som gjorda, och platsen blir första lektionen som inte är gjord. Ord du redan sett presenteras inte igen som nya ord, men testas i flervalsfrågan.
- Fliken **Navigering** visar alla nivåer med nivånummer, teman och tre små cirklar som fylls, med en ikon mitt i. Mitten är upphöjd som stegen på stigen (ljus upptill, skugga nedtill) och snäppet ljusare än kortet, i både ljust och mörkt läge. Den ofyllda delen av ringen är grå och matt: 🦔 hur många lektioner som är klara, 🍃 hur många av nivåns ord du förstår (Lätt eller Bra) och ❤️ hur många du kan stava (Lätt eller Bra i skrivövningen). Klar betyder att du gjort ett pass på lektionen, så överhoppade lektioner räknas inte. En helt klar nivå är lila och nivån du är på ljusare lila. Baren överst med alla lektioner ligger kvar högst upp när du scrollar.
- Överst står en bar, utan text och direkt på bakgrunden, med hur många lektioner du gjort av alla. Den ser ut som barerna på nivåkorten.
- Ett tryck på en nivå öppnar ett fönster med nivåns lektioner: nummer, tema, läge (✓ gjord, 🦔 du är här, ↷ överhoppad) och lektionens ord. Ett tryck på en lektion visar den på stigen under Idag. Din lektion ändras inte.
- **Repetera en nivå:** ett pass med tre delar, utan att din plats på stigen ändras: 1) ord från nivån du senast gav Svår eller Kan inte (högst 8, bara om det finns några), 2) 5 meningar att bygga, 3) 5 ord att skriva, inte samma som de svåra orden och helst ord du sett. Slutskärmen säger "Nivå N repeterad!", och Till stigen tar dig tillbaka till samma ställe på stigen som när du startade.
- På stigen öppnar ett tryck på en nivårubrik ett litet fönster med nivåns namn, ett centrerat kryss i en rund knapp uppe till höger som stänger, och två knappar: **Visa översikt för nivån** i samma färg som Starta pass, och under den en grå **Repetera föregående nivå** (inte på nivå 1).
- **Skog längs stigen:** står 1–2 figurer per nivå, jämnt utspridda: nivåer med jämnt nummer har två (vid 2:a och 5:e lektionen), udda nivåer en (vid 5:e lektionen). Ingen figur står direkt under nivårubriken, och hamnar platsen vid din lektion eller nästa flyttas figuren en lektion. Figurerna kommer i tur och ordning, så att alla visas lika ofta och samma figur aldrig står två gånger i rad. Figuren står på andra sidan om lektionen: gran, flugsvamp, kantareller, mossig sten, stubbe med dörr, ormbunke, lingonris, kotte eller två gröna björklöv som svävar och vaggar lite fram och tillbaka. Figurerna är SVG ritade i samma mjuka stil som igelkotten, med marken markerad under: en skugga i ljust läge och en ljusare jordfläck i mörkt läge. På två av platserna står blinkande lysmaskar i mörkt läge och en gran eller ormbunke i ljust läge. Blinkandet och lövens rörelse stängs av om telefonen är inställd på minskad rörelse. Skogen ser likadan ut varje gång och står inte vid din lektion och nästa, där igelkotten och startknappen står.
- Det går inte längre att byta nivå i appen. Har du hoppat över lektioner tidigare finns **Ångra hoppet** under Framsteg: det tar bort överhoppade ord du inte har övat på och går tillbaka till första lektionen med ord du inte sett.

## Ljud
- 🔊 finns vid ord och meningar i passen och på lektionssidan.
- Finns en ljudfil i `audio/` (listad i `data/audio.json`) spelas den. Annars används enhetens serbiska, bosniska eller kroatiska röst. Visar telefonen ingen röstlista alls, som ofta på iPhone, får telefonen välja röst för kroatiska. Har den bara röster för andra språk visas ett fönster med vilka språk som finns.
- AI-ljudfilerna skapas med `tools/make-audio.ps1` och Azure Speech. Det kräver en egen nyckel, som aldrig sparas i projektet.

## Betygssystem
| Knapp | Värde | Effekt |
|---|---|---|
| Kan inte | 1 | Börja om, visas snart igen |
| Svår | 3 | Kort intervall |
| Bra | 4 | Normalt intervall |
| Lätt | 5 | Längre intervall |

Intervall: 1 dag → 6 dagar → föregående × "lätthet" (startar på 2,5, minst 1,3).

## Dashboard ("Framsteg")
- **Din utveckling:** välj 7 dagar, 30 dagar eller 3 månader. Valet sparas i webbläsaren (`serbiska-chart-days`) och ligger kvar nästa gång. Staplar och datum hålls en bit från grafens kanter, och varje datum står centrerat under sin stapel, så att första och sista datumet får plats. Varje stapel har fyra delar, nerifrån: lila **Kan stava** (Lätt eller Bra i skrivövningen), blå Lätt, grön Bra och gul Svårt (samma gula som under ordförrådet). Ett ord du kan stava räknas bara i den lila delen och inte också som Lätt, Bra eller Svårt, så stapelns höjd är densamma som förut. Dagar sparade innan Kan stava fanns har ingen lila del.
- **Grafen:** staplade staplar per dag (per vecka vid 3 månader) med alla ord i Lätt, Bra och Svårt som de såg ut när dagen slutade, i samma färger som de runda knapparna. Svårt är rosa där, men knappen Svårt i passet är kvar i gult eftersom Kunde inte är rosa. Har en tabellvy. Från och med nu sparas läget varje dag. Dagar innan dess är en uppskattning utifrån senaste betyget på varje ord.
- **Ordförrådet** står överst, ovanför Din utveckling, i två delar med lila rubrik: **🍃 Passivt ordförråd** (ord du förstår) och **❤️ Aktivt ordförråd** (ord du kan stava). Varje del visar antalet ord du kan (Lätt eller Bra) av alla ord i appen, en bar som fylls med Lätt (blått) och Bra (grönt), och en knapp per nivå med antalet ord: Lätt, Bra, Svårt och Kan inte (passivt) eller Kan inte (aktivt, ord du skrivit helt fel eller markerat). Ett tryck på en nivå öppnar orden i bokstavsordning (serbisk ordning, *č ć đ š ž* efter grundbokstaven). Delarna ersätter de tidigare cirklarna och knapparna under Ditt ordförråd.
- Samma stil som Idag: kort överst med svit, lila rubrikband och runda knappar.
- Fönstren vid 🍃 och ❤️ högst upp visar också orden i bokstavsordning.
- **Exportera/importera** framsteg som JSON-fil (backup och flytt mellan enheter).

## Data
- **Innehåll** (JSON-databasen): `data/words.json`, `data/sentences.json`. Format i `CLAUDE.md`.
- **Framsteg:** webbläsarens localStorage, nyckel `serbiska-progress-v1`.
  - Finns bara på den enhet och i den webbläsare där du pluggar.
  - En statisk sida (GitHub Pages) kan inte skriva till JSON-filerna. Därför sparas framsteg lokalt.
  - På iPhone har appen på hemskärmen en egen lagring, skild från Safari.
  - Om framsteg inte kan sparas eller läsas visas en röd varning överst.
- Nu: 168 lektioner, 1003 ord, 977 meningar. Alla lektioner har meningar, och i alla lektioner kommer varje ord med i en mening i passet (3–6 meningar per pass).
- **Källor:** lektion 11–60 bygger på frekvenslistan och Wiktionary (CC BY-SA 4.0) och på meningar från Tatoeba (CC BY 2.0 FR). Lektion 61–100 är Claudes egna ordval och meningar, märkta `check` tills de är granskade. Materialet hämtas när lektioner skapas och sparas i `data/`, appen anropar inga externa tjänster. Källorna anges under Framsteg.

## Teknik
- Ren HTML/CSS/JavaScript, inga ramverk eller byggsteg.
- Måste köras via en webbserver (lokal server eller GitHub Pages), eftersom webbläsaren inte får läsa JSON-filer direkt från disken.
- Mobilanpassad, ljust och mörkt läge. Ett tryck på **Serbiska** högst upp öppnar ett fönster med ☀️ Ljust läge, 🌙 Mörkt läge och 📱 Som telefonen (förval). Valt läge är grönt, de andra grå. Valet sparas i webbläsaren under `serbiska-theme`, skilt från framstegen. Hög kontrast och mjuk 3D-känsla: knappar, kort och stigens cirklar är rundade med ljus upptill och skugga nedtill, och knappar trycks ner när du trycker på dem. Barer och ringar ser ut som runda rör som fylls, och tomma rör är ljusa och blanka. Grafens staplar är runda pelare, och igelkotten har ljus, skugga och glans.

## Publicering
GitHub Pages från ett publikt repo. `raw/` publiceras aldrig (`.gitignore`). Se `process.md`.

## Inte med i version 1
- Inloggning eller synk mellan enheter
- Skrivövningar (skriv det serbiska ordet själv)

## Backlog (idéer framåt)
- [ ] Fler lektioner: siffror, tid och datum, hemmet, väder, vanliga verb, presens
- [ ] Ljud via webbläsarens talsyntes (kolla om serbisk röst finns på telefonen) eller inspelningar från pojkvännen
- [x] Skrivövning: svenska → skriv på serbiska (steg 1, i dagens pass)
- [ ] Skrivövningen under Träna, och antal ord du kan skriva under Framsteg (steg 2)
- [ ] Lyssningsövning
- [x] Ikon: igelkottansikte på hemskärmen (`apple-touch-icon.png`, ritas av `tools/make-icon.ps1`)
- [ ] Offline-läge (PWA)
- [ ] Ta bort ord som strukits ur data från sparade framsteg
- [x] Ny ordning på orden och lektioner med 4–8 ord byggda kring situationer (2026-11-26)
- [x] Meningar till alla lektioner (2026-12-06)
- [ ] Pojkvännen granskar de 500 nya orden (`raw/Granskning-serbiska (1).xlsx`, fliken Nya ord)
- [x] Lägg in de nya orden i kategorierna under Träna (2026-11-27)

## Meningar och ord (2026-11-29)
- Ett ord i en mening räknas efter vad det betyder: *mi* i *Pomozi mi!* (mig) hör till ordet *meni / mi*, inte till *mi* (vi) eller *ja*. Former av pronomen hör bara till ord som är former av samma pronomen (*nas* av *mi*, *nju / je* av *ona*).
- Verbformer hör till sitt ord via grundformen, som appen lär sig från meningarna (*ostani* hör till *ostajem*).
- Varje mening ligger i den första lektionen där alla dess ord finns. En mening med ord som inte finns i ordlistan hamnar inte tidigare än lektionen den ursprungligen skrevs för.
- **Lektionsöversikten** visar samma meningar som passet (ungefär hälften så många som orden). Den öppnas i ett eget fönster, som nivåöversikten, ovanpå sidan du är på. Varje ord har ett litet löv (förstå) och ett litet hjärta (stava) i betygets färg: blå Lätt, grön Bra, gul Svår, röd Kan inte, grå inget betyg än. Ett tryck på dem öppnar ett fönster med ordet och två smala kolumner, 🍃 Förstå och ❤️ Stava, med fem knappar var: Lätt, Bra, Svår, Kan inte och en grå Inget betyg. Det nuvarande betyget syns genom att dess knapp är markerad. Inget betyg gör att ordet räknas som nytt (förstå) eller inte skrivet än (stava). Du kan välja ett annat betyg för vart och ett, och ordet schemaläggs om som om du gett betyget i ett pass. Lövet och hjärtat ritas om direkt, och lektionsfönstret ligger kvar. Längst ner finns Stäng, som i nivåöversikten. Under rubrikkortet finns länkar till förra och nästa lektion (*← Lektion N*, *Lektion N →*), som byter fönstret mot den lektionens översikt.
- **Repetitionen** (ord i mening, Repetera lektionen, Repetera nivå) använder bara meningar du redan sett. Appen sparar vilka meningar som visats i ett pass (`progress.seenSentences`). För tidigare pass räknas meningarna som passet tar i lektionerna före din lektion.
- **Nivåer:** ett tryck på en nivå (på stigen eller under Navigering) öppnar nivåns översikt direkt. Överst ett kort med hur många lektioner som är gjorda, *Nivå N* och nivåns tre ringar (🦔 lektioner, 🍃 ord du förstår, ❤️ ord du kan stava). Under det den gröna knappen *Repetera nivån*, lika stor som *Repetera lektionen*, som är grå och inte går att trycka på förrän alla lektioner på nivån är gjorda, och direkt under den en liten länk *Gå till föregående nivå* (inte på nivå 1) som öppnar föregående nivås översikt. Sedan lektionerna, och Stäng längst ner. Ett tryck på en lektion öppnar lektionens översikt.
- **Skrivövningen:** pronomenet först kan utelämnas eller skrivas med: *sam* och *ja sam* är båda rätt för "jag är". Bara pronomenet som passar den svenska översättningen godkänns (*ti sam* är fel).
- **Bygg meningen:** först visas bara den svenska meningen och valet *Brickor* eller *Skriv själv* under den. Brickorna eller skrivfältet visas när du valt. Valet sparas inte, du väljer varje gång. Skriver du själv räknas inte stor bokstav och skiljetecken, och saknade *č ć š ž đ* godkänns med en kommentar. Skriver du meningen helt rätt, med rätt specialbokstäver, får varje ord som står i sin grundform (inte böjt, som *kafu* för *kafa*) betyget Bra i skrivövningen, om det inte redan är Lätt. Orden visas under svaret: "Du kan stava: …".
- **Din lektion** är alltid den första lektionen som inte är gjord (inget pass och inte markerad). Platsen räknas fram ur passen i stället för att sparas för sig, så igelkotten kan inte hamna längre fram än lektioner som inte är gjorda.
- **Meningar med okända ord** (fältet `unknown`, t.ex. *Bili smo siromašni, ali sretni.* där *siromašni* inte finns i ordlistan) används inte i lektioner, repetition eller Träna. 75 meningar är märkta.

- **Grammatik på enstaka ord:** ett ord som inte står i sin grundform (t.ex. *želim*, *zovem se*) eller har grammatik kopplad går att trycka på i introduktionen av nya ord, efter svaret i Vad betyder ordet?, i svaret i skrivövningen och i lektionsöversikten. Fönstret visar betydelse, form, ordboksform och grammatik, som för ord i meningar. Grundform och böjning hämtas från meningarnas delar (parts) där ordet står likadant.
- **Bygg meningen:** efter svaret visas den rätta meningen med ord att trycka på för grammatiken, även när svaret är rätt.
- **Lektionsordning version 3 (2026-12-06):** dåtiden kommer före Sova och Hur var dagen?: lektion 40 I går 1, 41 I går 2, 42 Vad hände?. Tänka och säga, Hålla med och Ring mig! ligger på 61–63. Lektionerna emellan flyttade fram (18 → 17, 21–42 → 18–39). Sparade pass och din plats räknas om en gång när appen startar, så gjorda lektioner förblir gjorda. Har du kommit förbi lektion 40 hamnar igelkotten på första dåtidslektionen, eftersom den är ny för dig.
