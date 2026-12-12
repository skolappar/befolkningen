# Befolkningen

Befolkningen is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://befolkningen.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/befolkningen

> Var bor människor och varför? Bygg befolkningspyramider, placera länder i den demografiska transitionen och sortera push- och pullfaktorer.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Var bor människor och varför? Bygg befolkningspyramider, placera länder i den demografiska transitionen och sortera push- och pullfaktorer.

![Befolkningen](https://www.skolappar.org/images/bd25a37beb03b975a26102ad81006b27.png)

**Spela:** https://befolkningen.skolappar.org · **På Skolappar:** [skolappar.org/app/befolkningen](https://www.skolappar.org/app/befolkningen) · öppen källkod (MIT)

## Om appen

Befolkningen är geografi för åk 7–9 om var världens omkring 8 miljarder människor bor och varför befolkningen förändras. Eleven drar platser till tätt eller glest befolkat och får förklarat hur klimat, vatten, terräng och jord styr var vi bor. Eleven bygger befolkningspyramider genom att dra i staplarna, läser av påhittade länders pyramider och drar en markör i modellen över den demografiska transitionen till rätt stadium. Push- och pullfaktorer sorteras, och orsakskedjor om urbanisering och migration byggs i rätt ordning. Ett slutprov med förklaring efter varje svar knyter ihop allt.

Lgr22: GE.7-9.1.4, GE.7-9.2.3, GE.7-9.3.2. Gratis, utan konto och utan reklam.

## Läroplanen

Befolkningen följer Lgr22 och tränar det här centrala innehållet:

- **Geografi, åk 7–9 – Geografiska förhållanden, mönster och processer:** Orsaker till och konsekvenser av demografiska mönster och förändringar: befolkningsfördelning, befolkningsutveckling, migrationsmönster och urbanisering. (GE.7-9.1.4)
- **Geografi, åk 7–9 – Hållbar utveckling:** Samband mellan ekonomisk och social levnadsstandard och faktorer som demografi, jämställdhet, utbildning och naturresurser. (GE.7-9.2.3)
- **Geografi, åk 7–9 – Geografins metoder och verktyg:** Beskrivningar och analyser av platser och regioner med hjälp av kartor, enkla former av GIS, fältstudier och andra geografiska källor, metoder, verktyg och begrepp. (GE.7-9.3.2)

## Om Skolappar

Befolkningen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Befolkningen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
python3 -m http.server 8080
```

## Stationerna

1. **Var bor vi?** – dra en plats till "tätt" eller "glest" befolkat; förklaring med faktor (klimat, vatten, terräng, jord, jobb). 6 av 20 platser.
2. **Pyramiden** – dra i staplarna och bygg en växande, stabil eller krympande befolkning; läs av påhittade länders pyramider (genererade). 6 uppgifter.
3. **Transitionen** – dra markören i modellen över den demografiska transitionen (födelsetal, dödstal, befolkning) till landets stadium. 6 uppgifter, genererade tal och 15 beskrivningar.
4. **Push och pull** – dra eller tryck: driver faktorn bort eller lockar den? 8 av 26.
5. **Orsak och följd** – bygg kedjor om urbanisering, migration och befolkningsförändring i rätt ordning. 5 av 15.
6. **Slutprovet** – 8 av 27 frågor, ett försök, förklaring efter varje svar.

## Fakta

Siffrorna är avrundade (världen omkring 8 miljarder, drygt hälften i städer, Sverige drygt 10 miljoner).
Länderna i pyramiderna och transitionen är påhittade och visar typiska mönster; transitionsmodellen är schematisk.

## Integritet

Inget konto, inga externa anrop utom Skolappars kodsnutt `kotten.js` (anonyma räkningar). Stjärnor och ljudval sparas bara på enheten.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
