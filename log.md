# Logg

Append-only. Nyaste sist.

## [2026-10-31] setup | Första prototypen
- `flashcards.html`: enkel flashcard-app med SM-2, 20 ord, framsteg i localStorage.
- Knappen "Igen" bytte namn till "Kunde inte". Nya ord läggs till utan att framsteg nollställs.

## [2026-10-31] setup | Projektstruktur och version 1
- Skapade `CLAUDE.md`, `specs.md`, `process.md`, `log.md`.
- JSON-databas: `data/words.json` och `data/sentences.json`, 10 lektioner, 50 ord, 50 meningar, ijekavisk A1.
- Appen: `index.html`, `style.css`, `app.js`. Dagens pass (3 repetitioner, 5 nya ord, 5 meningar) och dashboard med export/import.
- Wiki enligt LLM Wiki-mönstret: `wiki/index.md` och första sidorna. `raw/` för privata anteckningar.
- Beslut: ijekavisk variant, latin + kyrilliska, GitHub Pages från publikt repo.

## [2026-10-31] fix | Test före leverans
- Automatiskt test av två hela pass och dashboarden.
- Rättat: "null" visades efter rätt byggd mening, och dashboarden kunde inte ritas (listor skickades direkt till sidan).
- "Bygg meningen" gäller nu meningar med minst 2 ord, så att alla lektioner får övningen.
- "1 dagar i rad" → "1 dag i rad".

## [2026-10-31] setup | Lokal testserver
- Datorn saknar Python och Node, så `.claude/serve.ps1` serverar appen med PowerShell på http://localhost:8000/.
- `.claude/launch.json` gör att Claude Code kan starta servern och öppna appen i sin webbläsarpanel.

## [2026-10-31] setup | Städning
- Tog bort `flashcards.html` (första prototypen, ersatt av `index.html` + `app.js`).

## [2026-10-31] setup | Överlämning till Claude Code
Status: version 1 klar och testad automatiskt, men inte testad i en riktig webbläsare än. Inte publicerad.
Nästa steg:
1. Starta en lokal server och låt användaren testa ett pass i webbläsaren.
2. Publicera på GitHub Pages. Användaren skapar GitHub-konto. Plan: Git for Windows installerat, Claude Code gör `git init`, commit och push. Repot måste vara publikt. Kontrollera att `raw/` inte kommer med.
3. Låt pojkvännen granska `data/words.json` och `data/sentences.json`.

## [2026-10-31] publish | Förberedelser för GitHub Pages
- Användaren testade ett helt pass i webbläsaren utan problem och skapade ett GitHub-konto.
- `git init` på grenen `main`. Ingen commit är gjord och inget är publicerat än.
- `.claude/` lades till i `.gitignore`. Kontrollerat att `raw/` och `.claude/` inte kommer med.
- Filerna genomsöktes efter personliga uppgifter: inga namn, e-postadresser eller adresser, men några omnämnanden av pojkvännen och hans familj.
- `process.md`: GitHub Desktop ersatt av arbetsgången där Claude Code sköter git.
- Omnämnandena av pojkvännen behålls. GitHub-namnet är anonymt.
- Projektets git använder GitHubs anonyma e-postadress. Säkerhetsspärren stoppade Claude från att ändra kontoinställningen och skapa repot, så användaren gör de klicken själv.

## [2026-10-31] publish | Appen publicerad
- Repo: https://github.com/HappyGnome01/serbiska (publikt). App: https://happygnome01.github.io/serbiska/
- Kontrollerat på den publicerade adressen: startsidan och datafilerna laddar, `raw/` och `.claude/` går inte att nå.
Nästa steg:
1. Testa på telefonen och lägg appen på hemskärmen.
2. Låt pojkvännen granska `data/words.json` och `data/sentences.json`.

## [2026-11-01] query | Framsteg på telefonen, nivåtest och källor
- Användaren: framstegen fanns inte kvar efter att appen lagts på hemskärmen, och innehållet känns för lätt.
- Sparkoden ser rätt ut. Trolig orsak på iPhone: hemskärmsappar har egen lagring, skild från Safari. Inte bekräftat på telefonen.
- Källor testade: Tatoeba (meningar, CC BY) och kaikki.org/Wiktionary (ord, böjning, ekavisk och ijekavisk form). Inga öppna CEFR-listor för serbiska hittades.
- Tatoebas serbiska meningar är ekaviska och mest på kyrilliska. Inget är ändrat i appen än, planen väntar på ok.

## [2026-11-01] fix | Framsteg på iPhone
- Användaren bekräftade förklaringen: hemskärmsappen och Safari har skild lagring.
- Röd varning visas om framsteg inte kan sparas eller läsas. Framsteg-sidan och `process.md` förklarar skillnaden.

## [2026-11-01] feature | Bygg meningen med tomma rader
- Varje ord har en tom rad och skiljetecknen står på plats. Brickorna saknar skiljetecken och första ordet har liten bokstav.
- Testat i webbläsaren med rätt och fel ordning, dubbletter, borttagna brickor och telefonbredd. Alla 75 meningar kan delas upp.

## [2026-11-01] content | Pilot: lektion 11–15
- 25 ord valda ur frekvenslistan och kontrollerade mot Wiktionary. 23 av 25 meningar kommer från Tatoeba, 5 omvandlade till ijekaviska.
- 3 av 25 meningar har `check: true`: `l13-s4`, `l14-s2`, `l15-s5`. Två av dem är egna, eftersom Tatoeba saknar korta svenska meningar med *jer* och *kažem*.
- Urvalet gjordes för hand ur 286 kortare kandidater. Svenska ordöversättningar är Claudes, utifrån Wiktionarys engelska.
- Källor anges under Framsteg. Fältet `source` lades till i `sentences.json`.
Nästa steg: användaren testar lektionerna och pojkvännen svarar på de tre markerade meningarna. Sedan beslut om utbyggnad till 300–500 ord, därefter nivåtestet.

## [2026-11-01] content | Granskning av piloten
- Pojkvännen godkände alla tre markerade meningarna. `check` togs bort.
- `l14-s2` fick komma före *jer*: *Ne mogu, jer idem kući.*

## [2026-11-01] fix | Flera rätta ordföljder
- Pojkvännen: både *Hvala, dobro* och *Dobro, hvala* går bra, och det senare är mest naturligt. `l1-s4` ändrades och fältet `alt` lades till.
- Användaren bekräftade att framstegen finns kvar efter omstart av hemskärmsappen.
- "1 repetitioner" rättat.

## [2026-11-01] feature | Graf under Framsteg
- Siffror med förändring, staplar per dag eller vecka, tabellvy och val av period, i umamis stil. Inga nya beroenden.
- Bygger på sparade pass, så formatet på framstegen är oförändrat. Färgerna klarade kontrollen för färgblindhet i ljust och mörkt läge.

## [2026-11-01] content | Lektion 16–60
- 225 nya ord och 225 nya meningar. Appen har nu 60 lektioner, 300 ord och 300 meningar.
- 141 meningar kommer från Tatoeba, en del omvandlade till ijekaviska eller feminina former. 84 är egna och har `check: true`.
- Wiktionary visade att *dole* är ekaviskt, så ordet blev *dolje*. Ekavisk skanning av alla meningar gav inga träffar.
- Granskningslista för pojkvännen: `raw/granska-lektion-16-60.md`, med fem ordfrågor om vad familjen säger.
Nästa steg: pojkvännen granskar listan, sedan nivåtestet.

## [2026-11-01] content | Granskning av lektion 16–60
- Pojkvännens ordval: *kuvam*, *juče*, *sto*, *Vaskrs* före Uskrs och *prodavnica* före trgovina. Reglerna står i `CLAUDE.md`.
- Ändrade meningar: `l30-s1`, `l30-s2` (molim te), `l31-s4`, `l47-s3`, `l49-s3`, `l52-s1`, `l52-s5`, `l58-s2`. Hans "l20-s2" tolkades som `l30-s2`.
- Övriga markerade meningar godkändes, och alla `check` togs bort.
- `l52-s5` innehåller inte längre lektionens ord *do*.
- Rättat: trasiga tecken i anteckningen till *sto*.

## [2026-11-01] feature | Nivåtest
- Anpassat test med 6 nivåer, 4 frågor per nivå och start på nivå 2. Resultatet anges som lektion.
- Ord som hoppas över sparas som sedda med `placed: true` och kommer tillbaka i repetitionen. `progress.placement` är nytt, gamla framsteg fungerar som förut.
- Ångra finns under Framsteg.
- Automatiskt testat i webbläsaren: alla vägar, befintliga framsteg, ångra, omtest och hopp över allt.

## [2026-11-01] feature | Fler repetitioner och fritt nivåval
- Repetitioner per pass går från 3 till 15 beroende på överhoppade och svåra ord.
- `progress.currentLesson` är nytt och håller reda på lektionen. Äldre framsteg utan fältet fungerar som förut.
- Nytt nivåtest ger valet att byta eller stanna, även till en lägre nivå. "Välj nivå" på startsidan byter nivå manuellt.
- Ord med riktiga framsteg ändras aldrig av ett nivåbyte. Testat automatiskt åt båda håll i webbläsaren.

## [2026-11-01] feature | Stig, tema, lektionssidor och grammatik
- Nytt tema med dämpade pastellfärger och runda former, i ljust och mörkt läge.
- Idag är nu en stig med 60 lektioner, streckad linje, nivårubriker och en igelkott vid din lektion.
- Lektionssidor visar ord och meningar. Repetition flyttar dig inte. Kommande lektioner går bara att titta på.
- `data/grammar.json` har 18 förklaringar för 38 lektioner, alla med `check: true`. Granskningslista: `raw/granska-grammatik.md`.
- Testat automatiskt i webbläsaren: lägen, repetition, riktigt pass, grammatikfönster, telefonbredd och mörkt läge.

## [2026-11-01] content | Granskning av grammatiken och kursiv serbiska
- Pojkvännens granskning: *Nemam kafu* ändrades till *Nemam kafe* (partitiv genitiv). Regeln står nu under negation och genitiv. Övrigt godkändes och alla `check` togs bort.
- Serbiska står nu i kursiv i `note` och `grammar.json`, märkt `*så här*`. Appen visar märkningen med funktionen `mixed`.
- *Normativna gramatika srpskoga jezika* (Matica srpska) är grammatisk referens. Claude har inte tillgång till boken, så inget i appen är kontrollerat i den.
- Grammatikfönstret stängs nu direkt, utan att ligga kvar osynligt.

## [2026-11-01] feature | Tassavtryck på stigen
- Stigen är nu en enda mjuk kurva utan knyck vid knapparna, ritad i riktiga pixlar och omritad när bredden ändras.
- Strecken ersattes av tassavtryck. Avtryck som skulle hamna under knappar, rubriker eller igelkotten hoppas över. Knapparna står glesare så att det får plats tassar emellan.
- Rättat: ordet "null" syntes på Idag och på lektionssidor, ett fel från bygget av stigen.

## [2026-11-01] feature | Glesare tassar, passets namn och ny stil på Framsteg
- Stigen har hälften så tätt mellan tassarna, fler svängar och kortare avstånd, så sidan blev kortare.
- Dagens pass visar lektionens nummer och namn. Texten om antal repetitioner, nya ord och tid togs bort.
- Framsteg har fått samma stil som Idag: fast kort överst, lila rubrikband och runda knappar.
- Lätt, Bra och Svårt öppnar ett fönster med orden. Det ersätter de utfällbara listorna. Grammatiken använder samma fönster.

## [2026-11-01] fix | Jämnare tassar på stigen
- Tassarna läggs nu ut sträcka för sträcka med lika stora mellanrum, en tass per 30 pixlar fritt avstånd. Regeln kommer från de sträckor användaren tyckte såg bra ut.
- Inga tassar mellan sista lektionen i en nivå och första i nästa.

## [2026-11-01] fix | Igelkotten niger
- Igelkotten fick ben som står still på marken. Kroppen sjunker ner över benen, lutar framåt och reser sig igen, i stället för att hela djuret svävar upp och ner.

## [2026-11-01] fix | Igelkottens tomgångsanimation
- Nigningen ersattes av en tomgång som i gamla Nintendo-spel: kroppen hoppar 2 pixlar mellan två lägen utan mjuka övergångar, och ögat blinkar var femte sekund.
- Stegen såg hackiga ut, så kroppen rör sig nu mjukt med 2,8 sekunder per andetag.

## [2026-11-01] fix | Flikarna ligger kvar överst
- Flikarna Idag och Framsteg ligger nu fast högst upp när man scrollar. Kortet med Dagens pass och kortet Dina framsteg scrollar bort med sidan.
- Igelkottens andetag kortades från 2,8 till 1,8 sekunder, fortfarande mjukt.

## [2026-11-01] feature | Flikar med ikoner längst ner
- Flikarna ligger nu längst ner på skärmen och visas som ikoner: två par tassavtryck (Idag), träd (Framsteg) och förstoringsglas (Välj nivå, ny egen flik).
- Kortet Dagens pass togs bort. Pass startas med knappen vid lektionen på stigen. Sviten syns nu bara under Framsteg.
- Nivåtestet togs bort. Gamla testresultat ligger kvar orörda i sparade framsteg men används inte.

## [2026-11-01] feature | Svit och ord du kan bredvid rubriken
- Bredvid rubriken Serbiska står nu 🔥 med antal dagar i rad och 🍃 med antal ord vars senaste betyg är Lätt eller Bra. Raden syns på alla sidor och uppdateras under passet.

## [2026-11-01] feature | Översikt, ny graf och cirklar
- Idag-ikonen visar två tassavtryck. Länken Till min lektion togs bort.
- Fliken Välj nivå heter nu Översikt och varje nivå har en bar med klara lektioner.
- Grafen under Framsteg visar staplade ord i Lätt, Bra och Svårt per dag. Framsteg sparar nu betygen per dag i `gradeDays`, ett nytt fält som inte påverkar befintliga framsteg. Äldre dagar uppskattas ur senaste betyget.
- Två cirklar visar ord du kan av orden i klara lektioner och av alla ord i appen.
- Lektioner klara räknar nu lektioner med gjort pass, samma som Översikt och cirklarna.
- De runda knapparna Lätt, Bra och Svårt visades som fyllda rutor och är nu runda.

## [2026-11-01] feature | Översikt visar nivåer utan att byta
- Ett tryck på en nivå under Översikt visar nivån på stigen under Idag, utan att din lektion ändras. Fliken Idag går tillbaka till igelkotten. Nivåbytet togs därmed bort ur appen, Ångra hoppet finns kvar.
- Texten om antal klara lektioner togs bort under Översikt, baren är kvar.
- Cirklarna flyttades ovanför Din utveckling.
- Svårt är rosa i graf och runda knappar under Framsteg. Knappen Svårt i passet är kvar i gult.

## [2026-11-01] content | Förslag på lektion 61-80
- 100 ord i 20 lektioner skrivna till `raw/forslag-lektion-61-80.md`. Inget är inlagt i appen, orden ska granskas först. Ingen dubblett mot appens 300 ord.

## [2026-11-02] content | Förslag på lektion 81-100
- 100 ord till i 20 lektioner skrivna till `raw/forslag-lektion-81-100.md`, så förslagen är nu 200 ord. Nivå 9 handlar om att föra samtal, nivå 10 om familjens år. Inget är inlagt i appen, orden ska granskas först.
- Ingen dubblett mot appen eller första förslaget, utom *sto* (hundra), som skrivs som *sto* (bord) och behålls medvetet.
- *ti* saknades i appen och ligger nu i lektion 82.

## [2026-11-02] content | Svar från pojkvännen
- Svaren är införda i ordförslagen: *marka*, *avgust*, *vidjećemo*, *snaja*, ny text för *slatko*. Inga frågor är kvar.
- Att vara, dåtid och framtid flyttades till lektion 61-64 i förslaget, övriga lektioner följer efter.
- `l2-s5` ändrades från *Izvini, molim?* till *Izvini?*. Ordvalen står i `CLAUDE.md`.

## [2026-11-02] feature | Markera som gjord, kullerbytta och informationsfönster
- Lektionssidan har knappen Markera som gjord, där du bara betygsätter orden. Det ger ingen svit och räknas inte som pass. Nytt valfritt fält `marked` på passen, befintliga framsteg påverkas inte.
- Igelkotten gör en kullerbytta när en hel nivå blir gjord.
- 🔥 och 🍃 öppnar fönster med mer information.
- Framsteg fick en krona som ikon.

## [2026-11-02] feature | Fliken Träna
- Ny flik med ek-ikon och 22 runda knappar: Svåra ord, 14 ämnen, nutid, dåtid och framtid och 4 grupper småord. Ringen runt knappen visar hur mycket du gjort.
- Kategorierna ligger i nya `data/categories.json`. Alla ord får övas, utom Svåra ord som bara har ord du betygsatt som svåra.
- Nytt valfritt fält `builtSentences` sparar meningar du byggt rätt. Befintliga framsteg påverkas inte.
- Lektioner längre fram än din lektion visas nu alltid som kommande, så att träning inte gör dem streckade.

## [2026-11-02] publish | Träna, Markera som gjord och kullerbytta
- Allt från dagens arbetspass pushat till GitHub Pages. De 200 ordförslagen ligger kvar privat i `raw/` och är inte inlagda.

## [2026-11-02] content | Lektion 61-100
- 200 ord och 200 meningar inlagda i `data/`, så appen har 100 lektioner, 500 ord och 500 meningar.
- Alla nya meningar är egna och har `check: true`, eftersom de inte är granskade.
- Kategorierna under Träna och grammatikförklaringarna är kopplade till de nya lektionerna. Fyra nya kategorier: Samtal, Jobb och studier, Kläder och handla, Djur och natur.
- Kontroll: giltig JSON, 5+5 i alla lektioner, inga dubbletter utom *sto*, inga ekaviska former i listan som söktes.

## [2026-11-02] publish | Lektion 61-100
- 100 lektioner, 500 ord och 500 meningar pushade till GitHub Pages. De 200 nya meningarna är ogranskade och har `check: true`.

## [2026-11-02] feature | Svårare svarsalternativ, 3D och Navigering
- Fel svar i flervalsfrågor väljs bland ord som liknar rätt svar i stavning, tema, kategori eller ordtyp.
- Ny färgskala med högre kontrast, och 3D-kanter på knappar, kort och stigens cirklar.
- Framsteg: texten om sedda ord och siffrorna över grafen är borttagna. Första cirkeln visar gjorda lektioner.
- Översikt heter Navigering och ligger före Framsteg. Klara nivåer blir lila med grön bock.

## [2026-11-02] feature | Mjukare 3D och rör
- Knappar, kort och stigens cirklar fick mjukare 3D och rundare hörn. Barer och ringar ser ut som runda rör.
- Lektioner klara och Pass totalt är borttagna från Framsteg, och Ord du kan heter Ditt ordförråd.
- Bockarna på lektioner och nivåer är borttagna. Nivån du är på i Navigering är ljusare lila.

## [2026-11-02] feature | Tomma rör, 3D-staplar och igelkott
- Cirklarna heter Avklarade lektioner och Ord du lärt dig.
- Tomma barer och ringar ser ut som ljusa rör i stället för hål. Grafens staplar har 3D.
- Ringarna under Träna har ljus bakgrund inuti.
- Igelkotten har fått ljus, skugga och glans i ögat.

## [2026-11-02] publish | Ny stil, Navigering och svårare alternativ
- Svårare svarsalternativ, ny 3D-stil med rör, Navigering med klara nivåer, enklare Framsteg och 3D-igelkott pushade till GitHub Pages.

## [2026-11-03] feature | Tillbaka, låst översta rad och 7 lektioner per nivå
- Tillbaka-knapp i passen: visar förra övningen och ångrar svaret där.
- Översta raden ligger kvar vid scroll och visar 🦔 med din lektion.
- En nivå är 7 lektioner, så det blir 15 nivåer. Navigering visar inte längre lektionsintervallet.

## [2026-11-03] feature | Lektionsfönster, betyg direkt och ljud
- 🦔 öppnar ett fönster om lektionen du är på.
- Tillbaka (←) står först bland knapparna. Repetitionen har Kan inte, Svår, Bra och Lätt direkt i stället för Visa svar.
- 🔊 vid ord och meningar. Spelar en ljudfil om den finns, annars enhetens röst. Skriptet `tools/make-audio.ps1` skapar AI-ljud med Azure Speech när en nyckel finns. Inga filer är skapade än: datorn har ingen serbisk röst och det finns ingen nyckel.

## [2026-11-03] publish | Tillbaka, 7 lektioner per nivå och ljudknapp
- Allt sedan förra pushen pushat till GitHub Pages. Grammatik per ord och mening är inte byggd.

## [2026-11-03] content | Grammatik per ord och mening
- Nytt fält `grammar` i `words.json` och `sentences.json`. 212 ord och 477 meningar pekar på de förklaringar som gäller just dem, resten har ingen.
- Kopplingarna föreslogs av regler (ord som *sam*, *li*, *u/na*, böjningstips i noten) och lästes sedan igenom. Ett 60-tal rättades för hand.
- Fyra nya förklaringar med `check: true`: *kući/kod kuće*, vart eller var, plural, oregelbundna verb.
- Appen visar Förklara grammatiken bara när ordet eller meningen har en förklaring. Lektionssidan visar alla förklaringar i lektionen.

## [2026-11-03] fix | Kroatisk röst hittades inte
- Appen frågade efter telefonens röster bara i ögonblicket du tryckte, när listan ofta är tom på iPhone. Nu laddas listan i förväg, och är den tom får telefonen välja röst för kroatiska.
- Både *hr-HR* och *hr_HR* känns igen. Hittas ingen passande röst visar fönstret vilka språk telefonen har.

## [2026-11-03] feature | Grammatik via tipset och startknapp vid igelkotten
- Knappen Förklara grammatiken är borttagen. Tipset med 💡 öppnar förklaringen när det finns en, i passen och på lektionssidan.
- Starta pass står bredvid igelkotten (74 av 100 lektioner), på andra sidan om lektionen (7) eller under, på en plats utan stigen (19). Kontrollerat för alla 100 lektioner i telefonbredd.

## [2026-11-03] feature | Starta pass på motsatt sida av stigen
- Knappen står på motsatt sida av stigen mot igelkotten, och höjden anpassas efter var det finns plats. Igelkotten flyttar till den trånga sidan när den ryms där.
- Kontrollerat för alla 100 lektioner i telefonbredd: 55 på motsatt sida (81 i samma höjd som lektionen), 45 bredvid igelkotten där lektionen står för nära kanten. Ingen knapp täcker stigen, en lektion eller nivårubriken.

## [2026-11-03] publish | Grammatik per ord, röst och startknapp
- Grammatik per ord och mening, grammatik via tipset, rättad röstsökning och startknappen på motsatt sida pushade till GitHub Pages.

## [2026-11-03] fix | Tyst uppläsning på telefonen
- Varken ljud eller fönster hördes på telefonen. Uppläsningen avbryts inte längre i onödan precis innan den startar, och den sparas så att webbläsaren inte slänger den.
- Hörs inget efter två sekunder, eller rapporterar telefonen ett fel, visas ett fönster med vald röst, röster appen ser, om appen öppnats från hemskärmen och orsaken.

## [2026-11-03] feature | Igelkott som appikon
- Ny ikon `apple-touch-icon.png` (180 pixlar): ett igelkottansikte med taggar, öron, glans i ögonen och rosa kinder. Ritas av `tools/make-icon.ps1` med Windows inbyggda ritfunktioner.
- Kopplad i `index.html` för hemskärmen och webbläsarens flik.

## [2026-11-03] publish | Rättad tyst uppläsning
- Bara rättningen av uppläsningen pushad. Igelkott-ikonen är inte pushad än.

## [2026-11-03] content | Ordrättelser från pojkvännen
- *dobrodošli* blir *dobro došli* (ord och mening), *na zdravlje* blir *nazdravlje* (ord och mening, med `check: true` eftersom ordböcker ofta skriver två ord), *On mnogo voli muziku* blir *On voli muziku*. Ord-id:n är oförändrade så att framsteg finns kvar.

## [2026-11-03] feature | Tillbaka till kortet och stillastående knappar
- Tillbaka efter ett svar visar samma kort utan svar, även på första steget. Pilen är en bild och står mitt i knappen.
- Svar och översättning tar plats innan de visas, och meningskortet har en minsta höjd på 300 pixlar. Knapparna står på samma höjd för alla 500 meningar i telefonbredd.
- Fönstren för 🦔, 🔥 och 🍃 har två lika stora knappar nära varandra, med mer luft över och under.

## [2026-11-03] publish | Ikon, ordrättelser och stillastående knappar
- Igelkott-ikonen, ordrättelserna, Tillbaka till kortet, stillastående knappar och fönstrens knappar pushade till GitHub Pages.

## [2026-11-06] feature | Skrivövning, steg 1
- Ny övning i repetitionen: du ser svenskan och skriver serbiskan, med knappar för *č ć š ž đ*. Byggd för att träna att få fram ord ur minnet, inte bara känna igen dem.
- Eget skrivschema per ord i nytt valfritt fält `progress.writing`. Befintliga framsteg påverkas inte. Ord med Bra eller Lätt kommer in med högst 3 nya per pass.
- Tolerant rättning: stor bokstav, skiljetecken och saknade specialtecken godkänns, en bokstav fel räknas som Svår.
- Passen sparar antal skrivna ord i fältet `written`. Träna och Framsteg kommer i steg 2.

## [2026-11-06] publish | Skrivövning, steg 1
- Skrivövningen med eget skrivschema pushad till GitHub Pages.

## [2026-11-07] feature | Startknappen, bock och kryss, flikbyte under pass
- Starta pass står nu snett under din lektion och igelkotten, aldrig ovanför. Kontrollerat för alla 100 lektioner i mobilbredd.
- Flervalsfrågor: grön bock eller rött kryss på svaret du valde. Texten under står i samma stil som "Vad betyder ordet?": "Hur lätt var det?" eller "Inte riktigt – ordet kommer tillbaka strax."
- Byter du flik under ett pass tar Idag dig tillbaka till steget. Trycker du på Idag under passet frågar appen om du vill avbryta.
## [2026-11-07] feature | 3D-bock och kryss, startknappens avstånd, grammatik per ord
- Bock och kryss ritas i blank 3D-stil. Skrivövningen och Bygg meningen har nu också bock eller kryss, färgat fält och text i rubrikstil.
- Starta pass står med ungefär samma avstånd (16 pixlar) till din lektion och igelkotten. Igelkotten står på den sida där stigen inte fortsätter neråt.
- Grammatik per ord: nytt valfritt fält `parts` i `sentences.json`. När översättningen visas kan du trycka på ord i meningen och se betydelse, grundform, tips och grammatikregeln för just den delen. Fungerar också i lektionsfönstret. Ord utan del slås upp i ordlistan.

## [2026-11-07] content | Ord för ord i lektion 1–20
- Alla 100 meningar i lektion 1–20 har fått `parts` som täcker alla ord, med grundformer för verb och böjda ord. Ej granskat av en som har serbiska som modersmål. *Veče je lijepo* är märkt `check` (ordets genus).
## [2026-11-07] feature | Form, grundform och genus per ord
- Ordfönstret i meningar visar nu en tabell: form (t.ex. *kafa*: nominativ singular), grundform och genus (femininum). Oböjliga ord visar bara "oböjligt".
- Nya fält `form` och `gender` i `parts`. Alla 306 delar i lektion 1–20 har fått dem, och grundform finns för alla böjbara ord. Ej granskat av en som har serbiska som modersmål.
## [2026-11-07] feature | Vardagliga namn på formerna
- Ordfönstret visar kasus med vardagliga namn och när de används: grundform, objektform, av-form, till-form, plats-form, med-form, tilltalsform. Fackordet står sist. Verb: nutid, uppmaning, att-form. Oböjliga ord: "ändras aldrig".
- Datan har kvar fackorden; appen översätter dem.

## [2026-11-07] content | Ord för ord i lektion 21–100
- Alla 400 meningar i lektion 21–100 har fått `parts` med betydelse, form, ordboksform och genus. Nu har alla 500 meningar det (1 496 delar). Kontrollerat att varje ord i varje mening är täckt.
- De gamla dåtidsformerna i påsk- och julhälsningarna (*se rodi*, *vaskrse*) är märkta `check`. Inget är granskat av en som har serbiska som modersmål.

## [2026-11-07] publish | Bock och kryss, flikbyte, grammatik per ord
- Allt från dagens arbetspass pushat till GitHub Pages.
## [2026-11-08] feature | Repetition i mening, Bygg meningen som text
- Ord du senast gav Kan inte eller Svår repeteras nu i en mening där ordet finns med, med ordet markerat. Du betygsätter ordet efter att ha sett översättningen. 483 av 500 ord hittar en mening, övriga får ett vanligt ordkort.
- Bygg meningen: efter Kontrollera visas meningen du byggde som vanlig text i en grön eller röd ruta, och den tomma brickraden döljs.
## [2026-11-08] feature | Lätt-ord bara i skrivövningen, Bra-ord i meningar
- Ord du senast gav Lätt tas inte med i repetitionen, bara i skrivövningen.
- Ord du gav Bra repeteras nu också i en mening, som ord du gett Kan inte eller Svår.
## [2026-11-08] publish | Repetition i mening
- Repetition i mening, Lätt-ord bara i skrivövningen och Bygg meningen som text pushat till GitHub Pages.
## [2026-11-08] content | baka och baba
- *baka* fick en note: man säger också *baba*, och *baka* är en smeknamnsform (hypokorism) av *baba*.


## [2026-11-10] feature | Stavade ord och ordningen på nya ord
- Ny räknare ✏️ i toppraden: ord du kan stava (senaste betyg Lätt eller Bra i skrivövningen), med eget fönster och ordlista.
- Framsteg: cirkeln Avklarade lektioner ersatt av Aktivt ordförråd (stavade ord). Ord du lärt dig heter nu Passivt ordförråd.
- Nya ord: det ord som visades sist kommer aldrig först i testet efteråt.


## [2026-11-10] fix | Hjärta och marginal i grafen
- Räknaren för stavade ord har ❤️ i stället för ✏️.
- Din utveckling: staplar och datum har marginal mot kanterna, och datumen centreras under stapeln. Sista datumet hamnade utanför vid 30 dagar.
- Pushnotiser skippas helt.


## [2026-11-10] publish | Stavade ord, hjärta och grafmarginal
- Pushat till GitHub Pages: räknaren ❤️ för stavade ord, Aktivt och Passivt ordförråd, ordningen på nya ord, marginal i grafen och *baka*-noten.


## [2026-11-11] feature | Extralektioner och Lektioner
- Träna: rubriken Svåra ord heter nu Extralektioner. Ny knapp 🎓 Lektioner bredvid Svåra ord, för ord och meningar från onsdagslektionerna.
- Ny fil `data/tutor.json` (tom än så länge). Orden ligger utanför stigen och dagens pass.


## [2026-11-11] content | Första onsdagslektionen
- `data/tutor.json`: 31 nya ord (våningar, rum, möbler, kök, *otvoriti/zatvoriti*, *stresan, opušteno, zabavno*), 23 befintliga ord via `refs` och 26 meningar med `parts`.
- Gjort om från ekaviska till ijekaviska (*lepo → lijepo*, *mleko → mlijeko*, *sviđa*), engelska översättningar till svenska, *sudorera* rättat till *sudopera*.
- `check: true` på *kauč*, *Volim da jedem voće i povrće*, *Ne jedem meso* och *Ovo je drugi sprat* (kompletterade eller egna).
- Appen läser `refs` så att befintliga ord delar betyg och inte blir dubbletter i flervalsfrågor.


## [2026-11-11] feature | Lektioner-orden i statistiken
- De nya orden från onsdagslektionerna räknas nu i 🍃, ❤️, cirklarna (av 531), Ditt ordförråd, grafen och Svåra ord.
- Lektioner-ord du kan kommer med i skrivövningen, så att de kan bli aktivt ordförråd.
- Kontrollerat att övningar under Träna redan uppdaterar statistiken. Det som saknades var Lektioner-orden.


## [2026-11-11] content | Fler onsdagslektioner
- `data/tutor.json`: 36 nya ord (*voljela bih, željela bih, bilo bi lijepo*, verb som *putovati, šetati, dodati, govoriti*, kläder, *med, džem, pekmez, marmelada*, *čovjek* m.fl.), 28 befintliga ord till via `refs` och 34 nya meningar (t-s27–t-s60). Totalt 118 ord och 60 meningar.
- Ekaviska gjorda ijekaviska: *volela → voljela, želela → željela, negde → negdje, lepo → lijepo, razumem → razumijem, gde → gdje, ovde → ovdje, čovek → čovjek*.
- Listor som *Možeš li da mi dodaš čašu/šolju/kašiku/nož* och *Voljela bih da …* delade upp i en mening per variant.
- `check: true` på *trenerka, duks, pekmez*, *Mi ćemo kuvati supu* och *Imaš li šećer?* (egna eller utan översättning i anteckningarna).


## [2026-11-11] publish | Onsdagslektioner och statistik
- *trenerka* och *duks* borttagna tills översättningen är säker.
- Pushat: Extralektioner med 🎓 Lektioner (116 ord, 60 meningar) och Lektioner-orden i statistiken.


## [2026-11-13] feature | Nivåöversikt och repetera nivå
- Navigering: bar överst med gjorda lektioner av alla. Tryck på en nivå öppnar en översikt med lektionerna och deras ord, och ett tryck på en lektion visar den på stigen.
- Stigen: tryck på nivårubriken ger Repetera förra nivån och Översikt för nivån. När en nivå blir klar frågar appen om du vill repetera den.
- Nytt pass Repetera nivå: 5 testord, svåra ord från nivån, 5 meningar att bygga och 5 ord att skriva.


## [2026-11-13] feature | Skog, ljust läge och enklare nivåfönster
- 💡-raden är vanlig text utan länk till grammatiken. Grammatiken nås via orden i meningarna.
- Nivå klar: frågan om repetition borttagen, knappen heter Nästa nivå och leder till stigen.
- Nivårubriken på stigen: litet fönster med kryss uppe till höger, Visa översikt för nivån överst och Repetera föregående nivå under.
- Repetera nivå: testet med 5 slumpade ord borttaget.
- Skog (träd, svampar, buskar, blommor) längs stigen.
- Tryck på Serbiska högst upp: välj ljust, mörkt eller som telefonen. Sparas under `serbiska-theme`.


## [2026-11-13] fix | Kryss, grå knappar, gräs och grå tassar
- Krysset i de små fönstren ritas som bild och står mitt i knappen.
- Lägesvalet: valt läge grönt, de andra grå. Nivåfönstret på stigen: båda knapparna grå.
- Skogen längs stigen har gräs och skugga under.
- Tassarna fram till din lektion är mörkare grå i stället för gröna, tassarna framåt ljusare.


## [2026-11-13] fix | Färgpennegräs och översiktsknappen
- Nivåfönstret: Visa översikt för nivån har samma färg som Starta pass.
- Tassarna fram till din lektion: opacitet 0,5 mot 0,4 framåt, alltså 10 procentenheter mörkare (ljusare i mörkt läge).
- Skuggan under skogen borttagen. I stället gräs ritat med ett SVG-filter som ger ojämna, korniga streck som med färgpennor.

## [2026-11-13] feature | Egen skog i igelkottens stil
- Emojis och färgpennegräs längs stigen ersatta med egna SVG-figurer i nordisk sagostil: gran, tall, flugsvamp, kantareller, kantig mossig sten, stubbe med dörr och lysande fönster, ormbunke, lingonris och liggande kotte. Skugga under i stället för gräs.
- Lysmaskar som blinkar långsamt på två platser, bara i mörkt läge. I ljust läge står en gran eller ormbunke där. Ingen blinkning vid minskad rörelse.
- Borttaget: `FOREST`-emojis, `grassSvg`, gräs-CSS och filtret `#pencil` i `index.html` (användes bara av gräset).
- Skälet: emojis ser olika ut på olika enheter och krockade i stil med igelkotten och gräset.

## [2026-11-13] fix | Tassarna 20 procent
- Tassarna fram till din lektion: opacitet 0,6 mot 0,4 framåt, alltså 20 procentenheter mörkare (ljusare i mörkt läge).

## [2026-11-13] fix | Ingen tall, tydligare mark i mörkt läge
- Tallen borttagen ur skogen. Dess platser har fått gran, kantareller och flugsvamp.
- Marken under figurerna: i mörkt läge en ljusare jordfläck (#5e5043) i stället för en svart skugga som inte syntes, så att figurerna inte ser ut att sväva. Ljust läge har kvar skuggan.

## [2026-11-13] feature | Fallande löv
- Två nya figurer i skogen: två gröna björklöv och ett gult lönnlöv som singlar ner, vaggar och tonar ut i en slinga. Stängs av vid minskad rörelse.
- Fix: med 12 figurer i `FOREST` valdes aldrig gran, lingon och löven, eftersom tal delbara med 3 redan betyder tom plats. Valet görs nu med `Math.floor(n / 3)`.
- `--glow-shift` heter nu `--anim-shift` och används av både lysmaskar och löv.

## [2026-11-13] fix | Färre skogsfigurer
- Skogen längs stigen har 1–3 figurer per nivå i stället för vid två av tre lektioner. Vilka lektioner som får en figur bestäms av nivå- och lektionsnummer, så det blir likadant varje gång.
- Tassarna 20 procentenheter mörkare än tidigare ändring (se ovan).

## [2026-11-13] fix | Löven vaggar i stället för att falla
- Björklöven svävar och vaggar lite på stället (4–5 s per vagg) i stället för att singla ner och tona ut.
- Det gula lönnlövet borttaget. Dess plats har fått kantareller.

## [2026-11-13] fix | Jämnare skog
- 1–2 figurer per nivå: jämna nivåer vid 2:a och 5:e lektionen, udda vid 5:e. Ingen figur direkt under nivårubriken.
- Figurerna tas i tur och ordning, så att samma figur inte står två gånger på en nivå. Stubben står kvar på nivå 11.


## [2026-11-13] feature | Skriv ord och aktivt ordförråd i statistiken
- Träna → Extralektioner: ny knapp ✏️ Skriv ord med skrivuppgifter på ord du förstår (Lätt eller Bra), utom de du redan gett Lätt i skrivövningen.
- Din utveckling: lila del underst i staplarna för ord du kan stava. De orden räknas inte också som lätt, bra eller svårt. `gradeDays` har fått fältet `spelled`, och äldre dagar utan fältet räknas som 0.
- Ditt ordförråd: ljuslila cirkel Kan stava, samma antal som ❤️.


## [2026-11-13] publish | Nivåöversikt, skog, ljust läge och aktivt ordförråd
- Kan stava-cirkeln står först under Ditt ordförråd.
- Pushat: nivåöversikt och repetera nivå, skog längs stigen, ljust och mörkt läge, grå tassar, Skriv ord och Kan stava i statistiken.


## [2026-11-15] fix | Inget nytt betyg på omtagen
- Ord som kommer tillbaka i slutet av passet frågar inte efter betyg igen. Betyget från första gången står kvar, både i repetition, repetition i mening, flervalsfrågor och skrivövningen.


## [2026-11-15] feature | Animering när ord kommer in i räknarna
- När 🍃 eller ❤️ ökar flyger ett löv eller hjärta från betygsknappen upp till räknaren, som studsar till. Räknarna uppdateras direkt när du ger betyg.


## [2026-11-15] publish | Omtag utan betyg och animerade räknare
- Pushat: inget nytt betyg på omtagen i slutet av passet, och löv eller hjärta som flyger till räknarna.


## [2026-11-18] content | Onsdagslektion om jul (*Božić*)
- `data/tutor.json`: 17 nya ord (*česnica, poseban, peći, post, tada, biljna hrana, važno, truditi se, djelo, riječ, misao, porodični, radostan, Badnji dan, grana, hrast, donijeti*), 13 befintliga via `refs` (bl.a. *Božić, slava, Hristos se rodi, crkva, običaj*) och 11 meningar (t-s61–t-s71).
- Lektionen är skriven som en text, så orden och meningarna är fristående: nya ord övas som ord och hela meningarna i Bygg meningen.
- Ekaviska gjorda ijekaviska: *hleb → hljeb, pre → prije, mleko → mlijeko, čovek → čovjek, dela → djela, reči → riječi, lepih → lijepih*. Den sista meningen delad i två (*Za Badnji dan donesemo granu hrasta u kuću.* och *Ima još lijepih običaja za Božić.*).
- `check: true` på aoristen *se rodi* och på *budu*.


## [2026-11-18] feature | Grammatik vid fel, tillbaka till samma ställe, 100 hjärtan
- Bygg meningen: vid fel går orden i den rätta meningen att trycka på för grammatiken.
- Efter Repetera lektionen och Repetera nivå tar Till stigen dig tillbaka till samma ställe på stigen.
- Ditt ordförråd, 🍃 och ❤️: orden i bokstavsordning.
- Fest vid 100 stavade ord: kullerbytta och hjärtregn, en gång (`progress.milestones.spelled100`).

## [2026-11-18] content | Tre meningar bytta
- l34-s5 *Teško je.* → *Da li je ukrštenica teška?* (Är korsordet svårt?)
- l7-s5 *Jedi, jedi!* → *Šta ona hoće da jede?* (Vad vill hon äta?)
- l39-s3 *Imaš pravo.* → *Prodavnica je pravo.* (Affären ligger rakt fram.), byggd på lektionens ord *pravo*.
- Alla tre är egna meningar och har `check: true`. *ukrštenica* är inte ett ord i appen än.


## [2026-11-18] publish | Julektion, grammatik vid fel och 100 hjärtan
- Pushat: julektionen i Lektioner, tre bytta meningar, grammatik i rätt mening vid fel, tillbaka till samma ställe efter repetition, bokstavsordning och fest vid 100 hjärtan.


## [2026-11-24] content | Förslag på 500 nya ord och idé om lektionsindelning
- `raw/forslag-lektion-101-200.json`: 500 föreslagna ord till lektion 101–200 (inte inlagda i appen). Ord som redan finns i `tutor.json` är utbytta.
- `raw/Granskning-serbiska.xlsx`: orden och 17 förslag på ändrade meningar, för pojkvännen att granska.
- `raw/ide-ordning-och-lektioner.md`: idé om att flytta fram vanliga ord och dela in lektionerna tematiskt med 4–8 ord. Tillagd i backloggen i `specs.md`.

## [2026-11-24] feature | Fest vid varje hundratal
- Festen för stavade ord visas vid 100, 200, 300 och så vidare. `progress.milestones.spelled` sparar högsta firade hundratalet. Äldre `spelled100` räknas som att 100 redan är firat.


## [2026-11-24] content | Ordförslagen omgjorda till situationslektioner
- `raw/forslag-lektion-101-183.json`: samma 500 ord i 83 lektioner med 4–8 ord, byggda kring situationer (t.ex. *Komma på besök*, *Betala*, *Hos läkaren*). Lika ord och motsatspar ligger i olika lektioner.
- `raw/Granskning-serbiska.xlsx` uppdaterad, med kolumnen Tidigare lektion. `raw/forslag-lektion-101-200.json` är den gamla versionen.
- `raw/forslag-lektion-101-200.json` borttagen (ersatt av `raw/forslag-lektion-101-183.json`).

## [2026-11-26] content | Pojkvännens granskning av 17 meningar
- Källa: `raw/Granskning-serbiska (1).xlsx`, fliken Meningar. Orden är inte granskade än.
- Bytta: l38-s3 *Voz još nije stigao.*, l21-s3 *Prekasno je.*, l40-s3 *Siđi dolje!*, l23-s3 *To je naše.*, l13-s4 *Čak i dijete to zna.*, l51-s3 *U čemu je problem?*, l54-s3 *Stvarno? Ne mogu da vjerujem!*, l30-s5 *Donesi vino, molim te.*, l52-s2 *Ne mogu da živim bez kafe.*, l35-s1 *Imam bijelu mačku.*, l34-s5 *Da li je srpski težak?*, l43-s4 *Ja plaćam!*, l17-s5 *Brojim od jedan do deset.*, l35-s2 *On ima crne oči.*, l48-s4 *Ona želi da radi u bolnici.*
- l42-s1 *Govorim bosanski.* → *Ne pričam dobro srpski.* *govorim* fick en note om att *pričam* är vanligare.
- Behållen: l96-s2 *Ovo ljeto idemo na more.* (låter mest naturlig enligt granskningen), utan `check`. *Ovog ljeta* och *Ljetos* står i noten.
- Gamla ordföljder som `alt` där granskningen sa att båda går: l38-s3, l13-s4, l30-s5.
- `CLAUDE.md`: nya regler om *pričam*, *prekasno*, *siđi*, *još nije*, *da* + presens, ton och språk och identitet.


## [2026-11-26] content | Ny lektionsordning efter situation
- 1000 ord (stigens 500 och de 500 föreslagna) i 167 lektioner med 4–8 ord kring en situation. Lektion 1–8 oförändrade. Kärnord tidigt (*sam/si/je, ti, kako, i, u, na, moj/tvoj*). Lika ord (siffror, veckodagar, månader, färger) utspridda. Orden behöll sina id.
- Meningarna flyttade automatiskt till första lektionen där alla deras ord finns. Meningarna i lektion 1–8 ligger kvar.
- 33 nya meningar (`n3-s1` till `n20-s3`) så att varje ord i lektion 1–20 har en mening, med flera av lektionens ord per mening. Alla har `check: true`.
- De 500 nya orden har `check: true` tills de är granskade.
- `categories.json` pekar på ord- och menings-id i stället för lektionsnummer. `grammar.json`: `lessons` omräknade.

## [2026-11-26] feature | 4–8 ord per lektion och konvertering av framsteg
- Alla ord i lektionen är nya ord (spärren på 5 borttagen). Två repetitioner färre per ord över fem, minst 3. Meningarna i passet väljs så att de täcker lektionens ord, ungefär hälften så många som orden.
- `migrateCurriculum()`: konverterar sparade framsteg en gång (`progress.curriculum = 2`). Gamla pass på lektion över 8 blir utan lektion (sviten finns kvar), nya lektioner med bara sedda ord räknas som gjorda, platsen räknas om. Körs också vid import av en äldre export.
- `CLAUDE.md`: nya regler för lektioner (4–8 ord, ungefär hälften så många meningar, sprid ut lika ord) och att id aldrig ändras.


## [2026-11-26] content | Lektion 1–8 med i omgörningen
- Lektion 1–8 hade lämnats orörda av misstag. Nu ingår de: kärnorden kommer redan i lektion 1–5 (*ti* i 1, *i* i 2, *sam/je* i 3, *moj/tvoj* i 4, *on/ona/si* i 5). Totalt 166 lektioner.
- Alla meningar, även de i gamla lektion 1–8, flyttade till första lektionen där alla deras ord finns. 19 nya meningar (`n1-s1` till `n20-s5`) så att varje ord i lektion 1–20 har en mening.
- Konverteringen räknar om alla gamla pass. Ord man redan sett presenteras inte igen som nya ord men testas i flervalsfrågan.


## [2026-11-26] publish | Ny lektionsordning
- Pushat: 166 situationslektioner med 1000 ord, meningar till lektion 1–20, pojkvännens granskning av 17 meningar och konvertering av sparade framsteg.


## [2026-11-27] feature | Repetition bakåt, cirklar med ikoner, sparad tidsram
- Repetitionen i dagens pass tar bara ord från lektioner före din lektion på stigen.
- Framsteg: Passivt ordförråd till vänster med 🍃, Aktivt till höger med ❤️ ovanför siffran.
- Vald tidsram i Din utveckling sparas (`serbiska-chart-days`).


## [2026-11-27] feature | Ordförrådet med barer, skrivövning bakåt, fler ord i Lektioner
- Skrivuppgifterna i dagens pass tar bara ord från lektioner före din lektion på stigen.
- Lektioner: 25 ord från appen som finns i onsdagsmeningarna men saknades i `refs` (t.ex. *ja, sam, je, kako, hvala*) är tillagda. Lektioner har nu alla appens ord som förekommer i lektionernas meningar.
- Framsteg (förslag): cirklarna och Ditt ordförråd ersatta av två delar, 🍃 Passivt och ❤️ Aktivt ordförråd, med antal, bar och en knapp per nivå.


## [2026-11-27] content | Meningar till lektion 21–40
- 44 nya meningar (`n21-s1` till `n40-s2`) så att varje ord i lektion 21–40 har en mening. Alla har `check: true`.
- Flyttningen av meningar: när två ord stavas likadant (*sto* = bord/hundra) räknas den tidigaste lektionen.

## [2026-11-27] feature | Kan inte i passivt ordförråd, gul Svårt i grafen
- Passivt ordförråd har en knapp för Kan inte. Svårt i grafen har samma gula färg som under ordförrådet.


## [2026-11-27] feature | Svåra ord och Skriv ord följer stigen, nya ord i kategorierna
- Svåra ord och Skriv ord tar bara stigens ord från lektioner före din lektion, och onsdagsorden som inte ligger på stigen.
- `categories.json`: de 500 nya orden indelade efter lektionstema (siffror, färger och pronomen till sina kategorier), och 96 meningar som saknade kategori tillagda där de har flest ord.

## [2026-11-27] publish | Ordförrådet med barer och meningar till lektion 40
- Pushat: Passivt och Aktivt ordförråd med barer och nivåer, Kan inte, gul Svårt i grafen, meningar till lektion 21–40, repetition och skrivövningar som följer stigen, fler ord i Lektioner och alla ord i kategorierna.


## [2026-11-29] fix | Meningar som inte hörde till lektionen
- Meningarna flyttades efter fel regler: *mi* (mig) räknades som *mi* (vi), fraser som *kako si?* räknades också som sina enskilda ord, och ord utanför ordlistan hoppades över. Nu matchas ord efter betydelse och grundform, och en mening med okända ord hamnar inte tidigare än lektionen den skrevs för. Lektion 13 har nu bara meningar om *mi, vi, oni, svi, zajedno*.
- 18 nya meningar så att varje ord i lektion 1–40 fortfarande har en mening.

## [2026-11-29] feature | Översikter, sedda meningar, skriv själv
- Lektionsöversikten: fast rad med Till stigen och lektionen, betygsmärke per ord som går att ändra, och samma meningar som passet.
- Nivåöversikten öppnas direkt med Repetera föregående nivå överst. Lektionerna i den öppnar lektionens översikt.
- Repetitionen använder bara meningar du sett (`progress.seenSentences`).
- Skrivövningen godkänner pronomen först (*ja sam* och *sam*).
- Bygg meningen: välj Brickor eller Skriv själv.


## [2026-11-29] fix | Igelkotten framför ogjorda lektioner
- Platsen på stigen sparades för sig (`progress.currentLesson`) och kunde hamna längre fram än ogjorda lektioner, t.ex. 12 när 8, 9 och 11 inte var gjorda. Nu räknas din lektion alltid fram som den första lektionen utan pass. Den går att starta, och tidigare lektioner är gjorda och går att repetera.

## [2026-11-29] feature | Prickar för betyg, raden vid scroll, välj byggsätt
- Lektionsöversikten: två prickar per ord (förstå och stava), grå utan betyg. Tryck för att ändra båda.
- Raden med Till stigen glider fram först när du scrollar ner.
- Bygg meningen: valet Brickor eller Skriv själv står under meningen, inga brickor innan du valt, och valet sparas inte.


## [2026-11-29] feature | Löv och hjärta i betygets färg
- Lektionsöversikten: prickarna ersatta av ett löv (förstå) och ett hjärta (stava) som fylls med betygets färg, grå utan betyg.
- Betygsfönstret: två kolumner, 🍃 Förstå och ❤️ Stava, under ordet.


## [2026-11-29] fix | Betygsfönstret
- Texten under Förstå och Stava borttagen. Betyget syns bara som den markerade knappen. Ny grå knapp Inget betyg, som tar bort betyget. Smalare knappar med mer luft.


## [2026-11-29] publish | Rättade meningar, översikter och igelkotten
- Pushat: meningar matchade efter betydelse, repetition med sedda meningar, lektions- och nivåöversikter med betyg (löv och hjärta), skrivövning med pronomen, Bygg meningen med brickor eller skriv själv, och igelkotten på första ogjorda lektionen.


## [2026-11-29] fix | Raden i översikten på iPhone, stavade ord i Skriv själv
- Den smala raden i lektionsöversikten hamnade bakom appens översta rad på iPhone, eftersom höjden mättes innan utrymmet för klockan räknats in. Nu mäts den varje gång raden visas, och raden ligger ovanpå.
- Skriv själv: en helt rätt skriven mening ger betyget Bra i skrivövningen till orden som står i sin grundform.


## [2026-11-29] publish | Raden på iPhone och stavade ord i Skriv själv
- Pushat: raden i lektionsöversikten mäts när den visas, och helt rätt skrivna meningar ger orden stavningsbetyg.


## [2026-11-29] fix | Meningar med ord du inte haft
- *Bili smo siromašni, ali sretni.* kom i lektion 16 fast *siromašan* aldrig funnits i ordlistan. 75 meningar med ord utanför ordlistan har fått fältet `unknown` och används inte i lektioner, repetition eller Träna.
- Bättre matchning: *sa* i *sa tobom* räknas som *sa*, ord i delar med flera ord får sin egen grundform, och verbformer kopplas till jag-formen (*spava* → *spavam*).
- 7 nya meningar så att varje ord i lektion 1–40 har en användbar mening.

## [2026-11-29] feature | Barer per nivå och Kan inte
- Navigering: varje nivå har tre barer med ikon: 🦔 lektioner klara, 🍃 ord du förstår, ❤️ ord du kan stava.
- Framsteg: Fel senast heter Kan inte i Aktivt ordförråd och i fönstret vid ❤️.


## [2026-11-29] feature | Bara förfallna ord i repetitionen
- Repetitionen i början av passet tar bara ord som är dags att repetera. Svåra ord kommer inte längre i varje pass, och passet fylls inte ut med ord som inte är dags än.

## [2026-11-29] publish | Okända ord, barer per nivå och förfallna ord
- Pushat: meningar med ord utanför ordlistan används inte, tre barer per nivå i Navigering, Kan inte i aktivt ordförråd och repetition av bara förfallna ord.


## [2026-11-30] feature | Cirklar i stället för barer i Navigering
- Varje nivå visar tre små cirklar som fylls, med 🦔, 🍃 och ❤️ i mitten, i stället för tre barer.


## [2026-11-30] fix | Igelkotten mitt i ringen, tonad insida
- Igelkotten i nivåernas ringar flyttad upp så att den står i mitten.
- Insidan av ringarna är snäppet mörkare än kortet (ljusare i mörkt läge), oavsett kortets färg.


## [2026-11-30] fix | Upphöjd mitt och grå ofylld ring i Navigering
- Mitten av nivåernas ringar har ljus upptill och skugga nedtill, så att den ser upphöjd ut som stegen på stigen.
- Den ofyllda delen av ringen är grå och matt i ljust läge, i stället för vit och lysande på de lila korten.


## [2026-11-30] fix | Ljusare mitt i ringarna i ljust läge
- Mitten av nivåernas ringar är ljusare än kortet även i ljust läge, som i mörkt läge.


## [2026-11-30] publish | Ringar i Navigering
- Pushat: tre ringar per nivå med igelkott, löv och hjärta, upphöjd ljusare mitt och grå ofylld ring.



## [2026-11-29] feature | Passets namn överst
- En liten rad överst i varje pass visar vilken lektion eller övning du gör.
- Fråga: nya ord i lektion 17 visades inte först. Orden har betyg sedan tidigare (fyra från gamla lektion 15, de andra finns i kategorierna Samtal och Små ord före ord), och ord du redan har betyg på presenteras inte igen, de testas direkt.

## [2026-12-01] feature | Frågeformer, genus, Navigering och nivåöversikten
- Skrivövningar godkänner både *da li*-frågor och verb + *li* (*Da li imaš brata?* = *Imaš li brata?*, *da li si* = *jesi li*), för ord och för meningar i Skriv själv.
- Kvinnliga former och neutrum i noten godkänns i skrivövningen (*ovaj* → även *ova*, *ovo*; *crven* → även *crvena*).
- Baren i Navigering ligger kvar högst upp när du scrollar.
- Nivåöversikten: kort med nivåns tre ringar, grön *Repetera nivån* (grå tills nivån är klar) och länken *Föregående nivå*. *Repetera föregående nivå* togs bort.
- Lektionsöversikten har en Stäng-knapp längst ner.

## [2026-12-01] feature | Lektionsöversikten i eget fönster
- Lektionsöversikten öppnas i ett eget fönster som nivåöversikten. *← Till stigen* och den smala raden vid scroll är borttagna. Ändrat betyg ritas om direkt i fönstret.
- Nivåöversikten: *Repetera nivån* lika stor som *Repetera lektionen*, texten om när den går att repetera borttagen, länken heter *Gå till föregående nivå* och står direkt under knappen.

## [2026-12-05] content | Meningsförslag med još och više i raw
- `raw/2026-12-05-jos-och-vise.md`: nio meningsförslag med kyrilliska, latin, svenska och granskning. Inte inlagda i `data/` än: kör ingest i Claude Code.
- Rättat i förslagen: *završio → završila*, *Ne puši više* (han/hon) → *Ne pušim više* (jag), kommatecken före *nego* borttaget.

## [2026-12-06] feature | Grammatik på enstaka ord, förra/nästa lektion, flera rätta svar
- Böjda ord (och ord med grammatik) går att trycka på i intro, efter flervalsfrågan, i skrivsvaret och i lektionsöversikten. Grundform och böjning hämtas från meningarnas parts.
- Bygg meningen visar meningen med grammatiklänkar även vid rätt svar.
- Lektionsöversikten har länkar till förra och nästa lektion.
- Skrivövningen: ord med snedstreck (*mene / me*) godkänns med en eller båda formerna. Rätt svar som inte är det efterfrågade ordet får en kommentar om vad som efterfrågades.

## [2026-12-06] content | Meningar för 20 lektioner, jutros och još malo
- 84 nya meningar för lektion 46, 52, 71, 73, 76, 80, 86, 87, 89, 90, 96, 99, 107, 108, 115, 120, 136, 139, 145 och 150. Alla ord i lektionerna finns i minst en mening, och meningarna använder bara ord från samma eller tidigare lektioner. Alla har `check: true`.
- n28-s3 ändrad till *Jutros sam bila umorna.* (I morse var jag trött) och flyttad till lektion 62, där *bila sam* lärs in. id oförändrat.
- *malo više* fick noten *Även: *još malo**, så båda godkänns i skrivövningen.
- Kvar utan meningar: lektion 151, 153, 154, 155, 157, 158, 159, 161, 162, 166.
- Förslag på var meningarna i `raw/2026-12-05-jos-och-vise.md` passar lämnades i chatten, inte inlagt än.

## [2026-12-06] content | Dåtiden flyttad fram till lektion 40–42
- I går 1, I går 2 och Vad hände? (förr 62, 63, 61) är nu lektion 40, 41, 42, precis före Sova och Hur var dagen?. Tänka och säga, Hålla med och Ring mig! (förr 17, 19, 20) är nu 61–63. 18 → 17 och 21–42 → 18–39. Lektion 43–60 och 64– har kvar sina nummer. Inga id ändrade.
- `CURRICULUM_VERSION` 3 i `app.js` räknar om sparade pass och platsen. Testat med påhittade framsteg (pass 1–30 → 1–27 och 61–63, plats 31 → 28).
- Meningar som använde ord som nu kommer senare flyttades: l11-s4 → 62, l16-s1 → 125, l18-s4 och l19-s2 → 57, l52-s3 och n26-s2 → 63, l53-s5 → 47, n24-s2 → 61.
- Nya meningar så att passet täcker alla dåtidsord: n40-s4, n40-s5, n41-s1, n41-s2, n42-s1, n42-s2, n42-s3. l63-s3 ändrad till *Došla sam kod bake.* (förr *kasno*, som nu kommer senare).
- `grammar.json`: lektionsnumren omräknade, dåtid tas upp i 16, 24, 40, 41, 42.

## [2026-12-06] ingest | Meningar med još och više
- Från `raw/2026-12-05-jos-och-vise.md`: *Još uvijek spava* (68), *Još nisam završila* (115), *Naspi mi još kafe* (32, där *mi* lärs in), *Još bolje* och *Više volim čaj nego kafu* (70), *Još malo*, *Ne pušim više* och *Nikad više* (69), *Danas imam više vremena* (80). Alla med `check: true`.
- Nya ord: *naspi* (lektion 24, häll upp!), *pušim* (69, jag röker), *završiti* (115, att bli färdig).
- Ny egen mening i lektion 24 så att *naspi* finns där: *Naspi malo više kafe, hvala.* *uzmi još* och *bilo je odlično* kommer inte med i passet för lektion 24 (8 ord, 4 meningar), men finns i repetitionen. I lektion 115 kommer *završiti* och *vrijedan* inte med i passet av samma skäl.
- Orden och meningarna lagda i kategorierna Mat och dryck, Nutid och Jobb och studier.

## [2026-12-06] content | Viktiga ord tidigare (lektionsordning version 4)
- Från lektion 17 kommer vardagslektioner varannan lektion: Länder (17), När du inte förstår (19), Närmaste familjen (23), Någon och ingen (25), Småprat (27), Bra fraser (29), Beskriva (31), Bara och redan (33). Lektionerna emellan flyttade bakåt i samma ordning som förut. Dåtiden är nu 50–52, Påsk 132, Julen 135, Slava 137. 168 lektioner = 24 hela nivåer.
- Avsteg från regeln om 4–8 ord: två nya lektioner med 4–5 viktiga ord som annars kom mycket sent: **Hos familjen** (21: *žao mi je, toalet, sviđa mi se, treba mi*) och **Små ord** (35: *od, do, o, prije, poslije*). Inga id ändrade.
- `CURRICULUM_VERSION` 4 i `app.js` (`V4_ORDER`, `lessonV4`): sparade pass från version 2 och 3 räknas om, och platsen blir första lektionen som inte är gjord. Testat med påhittade framsteg: plats 26 (version 3) → 17, och sedan 19, 21 … eftersom 18, 20 osv. redan är gjorda.
- Passet tar fler meningar (högst 6) om något av lektionens ord annars inte kommer med. Alla ord i lektion 1–40 kommer nu med i passet.
- Ordmatchningen känner igen andra former av verb med *se* (*tušira* → *tuširam se*).
- 14 meningar som använde ord som nu kommer senare flyttades (bl.a. l12-s4 → 120, l75-s3 → 69, n71-s3 → 53). 29 nya meningar så att alla ord i lektion 17–36 finns i en mening, bl.a. *Izvini, gdje je toalet?*, *Treba mi kafa!*, *Budim se prije mame.*, *Šta znaš o Srbiji?*, *Uđi i sjedi, ti si naš gost!*. Alla med `check: true`.
- Träna har en ny grupp **Högtider** med Julen, Påsk och Slava, som visas året om.
- Kvar utan meningar: lektion 154, 155, 156, 157, 159, 160, 161, 163, 164, 168.

## [2026-12-06] content | Meningar för de sista 10 lektionerna
- 36 nya meningar för lektion 154, 155, 156, 157, 159, 160, 161, 163, 164 och 168, bl.a. *Imam kišobran, za svaki slučaj.*, *Otvaram usta, boli me zub.*, *Jednu kafu za ponijeti, molim.*, *Nije važno, nisam protiv.*, *Nebo je puno zvijezda.* Alla med `check: true`.
- Nu har alla lektioner meningar. Meningarna använder bara ord från samma eller tidigare lektioner, och alla ord i de 10 lektionerna kommer med i passet.
- Meningarna lagda i kategorierna Samtal, Kropp och hälsa, Vardag och livet, Mat och dryck, Känslor och Djur och natur.
- Kvar: i många lektioner från 48 och framåt finns ord som inte är med i någon mening i passet (de äldre meningarna täcker inte alla ord).

## [2026-12-06] content | Alla ord med i passet
- 190 nya meningar för lektion 48–167, så att varje ord i varje lektion finns i en mening som passet visar. Meningarna kombinerar gärna flera av lektionens ord, t.ex. *Čekaj, gledaj i slušaj!*, *Stojim u redu na kasi.*, *Hodam kroz park.*, *Vjeridba je u maju, a vjenčanje u julu.* Alla med `check: true`.
- Meningarna använder bara ord från samma eller tidigare lektioner. Några utkast byttes ut när kontrollen visade att ett ord kommer senare (t.ex. *radim* kommer först i lektion 118, *beba* i 143, *djeca* i 142).
- l9-s3 (*Gdje je toalet?*) flyttad till lektion 21 och l54-s1 (*Izvinite, gdje je toalet?*) till 29, där orden finns. De låg kvar i lektion 158 sedan omflyttningen.
- Meningarna lagda i den kategori under Träna som har flest av lektionens ord.
- Nu: 977 meningar. Kontrollen i appen: inga meningar med senare ord, och inga ord utanför passet i någon lektion.