Medlemssidan tillhandahåller tjänster för alla D-sektionens medlemmar:

- Röstningssytemet D-cide för sektionens stormöten.
- Låshantering för sektionsrummen (se [[Wiki-sidan RumETT|RumETT]]).
- Bokning av diverse föremål såsom sektionsbilarna, golvytor och kameror. 
    - Själva bokningsprocessen administreras av Werk och inte WebbU själva.
- Verktyg för att skicka ut informationssutskick, som exempelvis sektionens veckomail.

Sidan är byggd med [Gatsby](https://www.gatsbyjs.org/), [React](https://react.dev/) och [Sass](https://sass-lang.com/). Bekanta dig gärna med dessa verktyg innan du börjar arbeta på hemsidan.

## Versionshistorik

| Datum      | Version | Namn        | Beskrivning             |
| ---------- | ------- | ----------- | ----------------------- |
| 2026-09-10 | 1.0.0   | Bo Rodin    | Första färdiga version. |

# Utveckling

## Förutsättningar

Den enda programvaran som krävs är [NodeJS](https://nodejs.org/en) 20.

> [!IMPORTANT]
> Det är viktigt att du använder just version 20. För att enklare hantera flera versioner av Node kan du med fördel använda [nvm](https://github.com/nvm-sh/nvm). Du kan dubbelchecka din nuvarande version med `node -v`.

## Snabbstart

Klona repository:t och navigera till katalogen:

```sh
git clone https://github.com/d-sektionen/medlem.git
cd medlem
```

Kopiera `.env.example` filen till `.env.development`.

Kör följande kommandon:

```sh
npm install
npm run dev
```

## Struktur

Projektet är baserat på full-stack ramverket Gatsby.js, men få av dess funktioner används fullt ut.
Till exempel används inte i nuläget Gatsbys GraphQL-funktioner. Den främsta Gatsby-konfigurationen ligger i `./src/config.js`.

Datahämtning görs via vanliga API anrop, där mestadels går till [[backend-tjänsten|backend.d sektionen.se]].
I `./src/components/request` finns det hjälpmetoder runt biblioteket [Axios](https://github.com/axios/axios) för att göra dessa anrop på ett smidigt sätt.

En viktig princip är att projektet enbart ska behöva byggas om baserat på filerna i kodbasen och inte några externa datakällor.

### Sidor

Sidorna är implementerade på ett något annorlunda sätt jämfört med normala Gatsby projekt.
Alla sidor defineras i `./src/config.js` och måste följa formatet som används där.
Dessa sidor samt layouten får deras konfiguration som attributer på `pageContext` egenskapen.
Detta exkluderar `path` och `component` som endast används internt.

### UI komponenter

Projektet har ett bibliotek av färdigbyggda och återanvändbara UI komponenter som ska användas när det är möjligt. Om du skapar någon komponent som skulle kunna vara användbar någon annanstans, extrahera gärna den till sin egen fil i `src/components` mappen.

### Layout

Layout-komponenten som wrappar samtliga sidor är definerad i `src/components/layout/layout.js`.

### Styling

Projektet använder CSS biblioteket [Sass](https://sass-lang.com/) för att styla samtliga komponenter via CSS moduler.
Dessa är definierade i katalogen `src/scss`.

## Distribuering

Hemsidan är byggd som en statisk webapp (alltså en enkel samling av HTML, CSS och JS filer) och hostad genom Github Pages.

Kör `npm run deploy` för att bygga och ladda upp projektet till Github Pages.

Glöm inte att pusha dina ändringar med git!
