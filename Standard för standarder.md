Standard-standarden är, trots det lekfulla namnet, en av de viktigare standarderna Webbutskottet bör
följa. Poängen med standarden är att upprätthålla någon form av konsekvens bland de övriga
standarderna vi försöker hålla oss till, och att fungera som en mall för att enkelt kunna förstå sig
på andra standarder.

## Versionshistorik

| Datum      | Version | Namn        | Beskrivning                                      |
| ---------- | ------- | ----------- | ------------------------------------------------ |
| 2025-11-12 | 1.0.0   | Malte Klüft | Första draft av standard-standarden.             |
| 2025-11-13 | 1.1.0   | Malte Klüft | Första färdiga versionen av standard-standarden. |

## Domän

Standard-standarden gäller för alla Webbutskottets standarder på wikin.

## Ordlista

- En **standard** definieras i det här dokumentet som en samling riktlinjer som bör följas för att
  förenkla överlämning mellan olika årskullar av Webbutskottet. Standarder är inte hårda regler och
  inte alla projekt kommer följa dem till fullo, utan agerar istället som en målsättning för att
  alla nuvarande och framtida medlemmar i Webbutskottet ska ha samma vision för hur ett projekt bör
  utvecklas.

## Strukturen hos en standard

### Rubrik

En standards rubrik bör börja med "Standard för" och sedan vad standarden gäller. I huvudsak handlar
detta om att separarera dem från andra sidor på wikin och se till att alla standarder hamnar nära
varandra i alfabetiska menyer, men även för att läsare snabbt ska kunna urskilja vilka sidor som
räknas som en standard. Rubriken bör även tydligt och kortfattat signalera standardens domän.

### Introduktion

I början av varje standard, innan någon rubrik, ska en kort introduktion av standarden skrivas.
Introduktionen beskriver i relativ tydlighet syftet med standarden och kontextualiserar resten av
dokumentet och fungerar som början på en röd tråd genom dokumentet; utan en effektiv introduktion
blir tekniska standarder och specifikationer ofta svåra att navigera.

### Versionshistorik

Efter introduktionen bör en versionshistorik skrivas. Denna tar formen av rubriken
"Versionshistorik" följt av en markdown-tabell med följande mall:

```md
| Datum | Version | Namn | Beskrivning |
| ----- | ------- | ---- | ----------- |
|       |         |      |             |
```

Tabellen innehåller följande:

- **Datum:** Dagens datum i YYYY-MM-DD format.
- **Version:** Dokumentets version i semver format, med start 1.0.0.
- **Namn:** Tilltalsnamn samt efternamn för versionens författare, viktigt att författaren själv får
  bestämma i vilken form detta skrivs. I fallet där det finns flera författare bör formatet "a, b
  och c" användas.
- **Beskrivning:** Kortfattad beskrivning av versionens förändringar. Ska vara hel mening inklusive
  punkt.

### Domän

Efter versionshistoriken bör standardens domän definieras, under rubriken "Domän". En standards
domän definierar var standarden börjar och slutar, samt eventuella undantag. Det är viktigt att
standardens domän är entydigt bestämd, alltså att det inte går att missuppfatta när en standard
applicerar eller inte. Det kommer ofta uppstå situationer då det inte är tydligt om en standard
gäller eller inte, eller då alla i utskottet upplever att en standard borde gälla, då kan domänen
vidgas—undvik dock att krympa domänen om det inte upplevs som nödvändigt eller att domänens syfte
inte längre följs.

### Ordlista

Många standarder introducerar ovanliga eller tvetydiga ord, därför inkluderas en ordlista i varje
standard, under rubriken "Ordlista". I fallet där ett ord bör definieras eller där det är viktigt
att en specifik definition används bör ordet inkluderas i ordlista-delen av standarden. Det är ok
att lämna ordlistan tom, skriv i så fall texten "Denna standard har ingen ordlista." under
"Ordbok"-rubriken.

### Huvudsakligt innehåll

Efter all formalia kommer standardens huvudsakliga innehåll, under passande rubriker. Försök
inkludera många exempel i innehållet för att tydligare visa vad du menar; text kan vara missvisande
eller lätt missförstått.

## Våga ha åsikter

En av de huvudsakliga poängerna med en standard är att minska antalet val som varje medlem av
Webbutskottet måste göra, var inte rädd för att tydligt bestämma hur en viss text ska skrivas eller
exakt vad som ska gälla. Smaken är som baken, och därför är det viktigt att vi väljer _någon_ smak
som alla måste följa, exakt vilken smak är inte superviktigt.

## Motivera dina val

För att en standard ska följas är det viktigt att varje val och riktlinje motiveras, så att framtida
läsare kan förstå varför valet gjordes och hur de ska förhålla sig till det.

## Inkludera alla, även de som inte är närvarande

Det är lätt att tänka sig att ett standard-dokument är "objektivt" eller "vetenskapligt", men
eftersom vi alla är människor är det superduperviktigt att aktivt vara medveten om språket som
används i en standard, och se till att det är inkluderande och respektfullt inte bara mot
Webbutskottets nuvarande medlemmar utan även mot _alla framtida medlemmar_. Detta kan exempelvis
innebära att använda könsneutrala ord och uttryck eller att undvika vissa formuleringar och ord.
