# CLAUDE.md – instruktioner för Claude Code

Den här filen läser Claude Code automatiskt i början av varje arbetspass.

## Projektet
En webbapp för att lära sig **serbiska** på 5–10 minuter per dag.
- **Mål:** kunna prata med pojkvännens familj och vänner (middagar, besök, fester, småprat).
- **Variant:** ijekavisk serbiska (som i Bosnien), t.ex. *mlijeko, hljeb, lijepo, gdje*.
- **Alfabet:** latin som huvudskrift, kyrilliska under (genereras automatiskt av appen).
- Fullständig specifikation: `specs.md`. Arbetsgång: `process.md`.

## Användaren
- Nybörjare i serbiska (A1).
- Vill lära sig **bygga appar med AI**, inte koda på djupet. Förklara därför *vad* du ändrar och *varför* på en övergripande nivå (vilka filer, vilken effekt), inte rad för rad, om hon inte frågar.
- Svara på svenska. Var rak och kritisk: säg till om en idé är dålig, krånglig eller missar något.

## Regler
- **Radera, flytta eller döp aldrig om filer eller mappar** utan att först fråga och säga exakt vad du tänker göra.
- Gör **små, avgränsade ändringar**, en funktion i taget. Vid större ändringar: beskriv planen kort och vänta på ok.
- Efter varje ändring: säg **hur hon testar den**.
- Uppdatera `log.md` efter varje arbetspass. Uppdatera `specs.md` när appens beteende ändras.
- **Inga ramverk, inget byggsteg, inga externa beroenden.** Ren HTML/CSS/JavaScript så att GitHub Pages kan servera filerna direkt.
- Kod: namn på engelska, kommentarer på svenska.
- `raw/` är privat och publiceras aldrig (står i `.gitignore`). För aldrig över namn eller privata detaljer därifrån till `data/` eller `wiki/`.
- Framsteg sparas i webbläsarens localStorage under nyckeln `serbiska-progress-v1`. Ändra aldrig formatet så att befintliga framsteg försvinner. Behövs ett nytt format: skriv kod som konverterar det gamla.

## Filstruktur
| Fil/mapp | Innehåll |
|---|---|
| `index.html` | Sidans skelett |
| `style.css` | Utseende |
| `app.js` | All logik: pass, repetitionsalgoritm, dashboard |
| `data/words.json` | Ordförråd (JSON-databasen) |
| `data/sentences.json` | Exempelmeningar |
| `data/grammar.json` | Grammatikförklaringar kopplade till lektioner |
| `data/audio.json` | Lista över ord och meningar som har en ljudfil |
| `audio/` | AI-ljudfiler, en per ord och mening (`<id>.mp3`) |
| `apple-touch-icon.png` | Appens ikon på hemskärmen, ett igelkottansikte |
| `tools/make-icon.ps1` | Ritar ikonen. Kör igen om den ska ändras. |
| `tools/make-audio.ps1` | Skapar ljudfilerna med Azure Speech. Nyckeln läggs i miljövariabler, aldrig i en fil. |
| `data/tutor.json` | Ord och meningar från onsdagslektionerna: `{ refs: [...], words: [...], sentences: [...] }`. Övas under Träna → Lektioner, ligger utanför stigen. |
| `data/categories.json` | Kategorierna under Träna. Pekar på ord och meningar med id (`words`, `sentences`), inte på lektionsnummer. Nya ord och meningar som passar en kategori läggs till här. Gruppen Högtider (Julen, Påsk, Slava) visas året om; inga privata datum i datan. |
| `specs.md` | Vad appen ska göra |
| `process.md` | Hur vi arbetar, steg för steg |
| `log.md` | Logg över allt som gjorts (bara tillägg, inget raderas) |
| `wiki/` | Kunskapsbas om serbiska och kulturen (LLM Wiki) |
| `wiki/index.md` | Katalog över alla wikisidor |
| `raw/` | Privata råanteckningar, t.ex. ord hon hört (publiceras inte) |

## Språkinnehållet (data/)
- **Grammatisk referens:** *Normativna gramatika srpskoga jezika* (Piper, Klajn, Dragićević; Matica srpska). Den väger tyngst i grammatikfrågor, och pojkvännens omdöme gäller vad som är naturligt. Claude har inte tillgång till boken: påstå aldrig att något är kontrollerat i den, utan skriv `"check": true` när du inte kan belägga regeln.
- **Kursiv serbiska:** när svenska och serbiska blandas står serbiskan i kursiv. Gäller svar i chatten, `log.md`, wikin, `note` och texterna i `grammar.json`, där den märks `*så här*`.
**words.json**: `{ id, lesson, theme, sr, sv, note?, check?, grammar? }`
**sentences.json**: `{ id, lesson, unknown?, sr, sv, note?, alt?, check?, source?, grammar?, parts? }`
- `unknown` listar ord i meningen som inte finns i ordlistan (t.ex. `["siromašni"]`). Sådana meningar används inte i lektioner, repetition eller Träna, så att hon aldrig får ett ord hon inte haft. Listan räknas ut i appen med `wordPositions` och skrivs in med ett skript. Räkna om den när ordlistan ändras, och ta bort fältet om de saknade orden läggs till. Nya meningar ska bara använda ord som finns i ordlistan.
- `parts` förklarar meningens delar ord för ord, i meningens ordning: `{ sr, sv, form, base?, gender?, note?, grammar?, check? }`. `sr` är ett eller flera ord ur meningen som de står där (*je prošao*), `sv` betydelsen här, `form` formen på svenska (*nominativ singular*, *presens, jag-form*, *dåtid, han/den-form (manlig)*, *imperativ, du-form*, *oböjligt*), `base` grundformen (*proći*, *kafa*; utelämnas bara för oböjliga ord), `gender` `m`, `f` eller `n` för substantiv, adjektiv och dåtidsformer. Täck alla ord i meningen. Alla meningar har `parts`, och nya meningar ska få det när de läggs till. `form` skrivs med fackord i datan; appen visar vardagliga namn (grundform, objektform, av-form …).
**grammar.json**: `{ id, title, lessons, text, examples, check? }`, där `lessons` är lektionerna där regeln tas upp, `text` en lista med stycken och `examples` par av serbiska och svenska.
- `grammar` i ord och meningar listar id från `grammar.json` som gäller just det ordet eller den meningen. Det är det appen visar. Koppla bara det som syns i ordet eller meningen: *danas* får ingen, *Idem kući* får `presens`, `oregelbundna` och `kuci`. Nya ord och meningar ska få fältet när de läggs till.
- **id ändras aldrig**, inte ens när ett ord eller en mening flyttas till en annan lektion: sparade betyg hänger på id. Därför stämmer siffran i id inte alltid med `lesson`. Nya ord: `l<lektion>-<ord-utan-diakritiska-tecken>` (lägg till en siffra om id:t redan finns). Nya meningar: `n<lektion>-s<nummer>`.
- **tutor.json** (onsdagslektionerna): samma fält som words och sentences men utan `lesson`, och med `date` (lektionens datum, `ÅÅÅÅ-MM-DD`). id-format: `t-<ord-utan-diakritiska-tecken>` och `t-s<nummer>`. Meningar får `parts` och `"source": "lektion"`. Ord som redan finns i `words.json` läggs i `refs` (deras id) i stället för att dupliceras, så att de delar betyg och inte dyker upp två gånger i flervalsfrågor. Ge inte ett nytt ord samma svenska översättning som ett befintligt. Läraren skriver ekaviskt: gör om till ijekaviska och skriv den ekaviska formen i `note`. Översätt till svenska. Inga namn eller privata detaljer.
- Skriv **bara latin** i `sr`. Appen gör kyrilliska.
- En lektion = **4–8 ord kring en situation** (t.ex. "Bestämma en tid"), och ungefär **hälften så många meningar** som ord. Passet tar fler meningar (högst 6) om något ord annars saknas, men skriv hellre meningar som har flera av lektionens ord. Varje ord ska finnas i minst en mening i sin lektion, och en mening får gärna ha flera av lektionens ord. Meningarna använder lektionens ord och i övrigt helst bara tidigare ord, och är helst 4–7 ord långa.
- **Sprid ut lika ord:** veckodagar, färger, siffror och motsatspar läggs 2–3 åt gången i olika lektioner, inte alla i samma.
- **Ordningen** finns i `words.json` (`lesson` och `theme`). Alla lektioner gjordes om 2026-11-26. 2026-12-06 flyttades dåtiden fram: I går 1, I går 2 och Vad hände? är lektion 40–42 (före Sova och Hur var dagen?), och Tänka och säga, Hålla med och Ring mig! blev 61–63. Samma dag (version 4) lades viktiga lektioner varannan lektion från 17, plus två nya: Hos familjen (21) och Små ord (35), med 4–5 ord var. Dåtiden blev då 50–52. Byts lektionsnummer igen behövs en ny `CURRICULUM_VERSION` i `app.js` som räknar om sparade pass. Lektioner som saknar meningar får dem i omgångar om 10, före där hon är på stigen.
- De 500 orden från förslaget har `"check": true` tills pojkvännen granskat dem.
- **Nybörjarnivå:** korta meningar, vanliga ord, fraser som helheter ("chunks", t.ex. *drago mi je*) snarare än grammatikregler.
- Teman utgår från verkliga situationer med familj och vänner.
- **Ijekaviska former.** Skriv ekavisk form i `note` när den skiljer sig.
- **Ordval som granskats:** *kuvam* (inte kuham), *juče* (inte jučer), *sto* (inte stol), *Vaskrs* före Uskrs, *prodavnica* före trgovina, *marka* (inte dinar), *avgust* (inte august), *vidjećemo* (inte vidjet ćemo), *snaja* före snajka och snaha, *Izvini?* eller *Molim?* (inte Izvini, molim?), *dobro došli* (inte dobrodošli), *nazdravlje* (inte na zdravlje), *prekasno* (inte previše kasno), *pričam* före *govorim* i vardagligt tal, *Ne pričam dobro srpski* (inte govorim malo srpski), *siđi* för att komma ner, *još* före *nije* (*Voz još nije stigao*).
- **Da + presens:** efter *želim, mogu, hoću* skriver vi *da* + nutid (*želi da radi*), som serber oftast säger. Infinitiv (*želi raditi*) är också rätt men vanligare i Kroatien och delar av Bosnien.
- **Ton:** undvik meningar som låter irriterade eller som order. *U čemu je problem?* hellre än *Koji je tvoj problem?*, och *molim te* med uppmaningar.
- **Språk och identitet:** vilket språk man säger att man talar (*srpski, bosanski*) hänger ihop med identitet. Appen lär ut *srpski*.
- **Informellt:** *molim te*, inte bara *molim*, när man ber någon man säger du till om något.
- **Feminina former** när användaren pratar om sig själv (*sita sam, umorna, sretna*).
- Skriv grammatiktips i `note` när ett ord böjs (t.ex. *kafa → kafu*).
- Är du osäker på om något är korrekt och naturligt: säg det och sätt `"check": true` så hon kan fråga pojkvännen.
- `source` anger var en mening kommer ifrån, t.ex. `tatoeba:3253759`. Egna meningar saknar `source` och får `"check": true`.
- `alt` listar andra rätta ordföljder med samma ord, t.ex. `["Hvala, dobro."]`. Serbiskans ordföljd är fri, så lägg till `alt` när flera ordningar låter naturliga.
- Meningar får inte börja med ett egennamn: "Bygg meningen" ger första ordet liten bokstav.
- Kontrollera att JSON-filerna är giltiga efter varje ändring.

## Wiki (LLM Wiki-mönstret)
Wikin är en kunskapsbas som **du underhåller**: hon läser, du skriver. Den växer med varje källa och fråga.
- Varje sida är en markdown-fil i `wiki/` med rubrik, kort sammanfattning och länkar till relaterade sidor.
- `wiki/index.md` listar alla sidor med en rad beskrivning. Uppdatera den när du skapar eller ändrar sidor.

### Arbetsflöden
- **Ingest** ("ingest raw/fil.md"): läs filen → föreslå vad som ska bli nya ord, meningar och wikisidor → efter ok: uppdatera `data/`, `wiki/` och `wiki/index.md` → logga.
- **Query** (frågor om serbiska, t.ex. "varför blir kafa kafu?"): svara utifrån `wiki/` först. Erbjud att spara bra svar som en ny wikisida.
- **Lint** ("kör lint"): kontrollera att JSON är giltig, att varje lektion har 4–8 ord och att varje ord finns i minst en mening i sin lektion, dubbletter, ekaviska former som smugit in, saknade `note` vid böjning, att `wiki/index.md` stämmer och att länkar fungerar. Rapportera, ändra inget utan ok.

## Logg
`log.md` är append-only. Format:
```
## [ÅÅÅÅ-MM-DD] typ | rubrik
- vad som gjordes
```
Typer: `setup`, `feature`, `fix`, `content`, `ingest`, `query`, `lint`, `publish`.
