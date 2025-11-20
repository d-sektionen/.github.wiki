En README är ett förklarande dokument som introducerar ett projekt samt (ofta) förklarar hur projektet installeras, körs och möjligtvis hur det konfigureras. En bra README sparar många timmars missförstånd för både utvecklare och användare.

## Versionshistorik

| Datum | Version | Namn | Beskrivning |
| ----- | ------- | ---- | ----------- |
|2025-11-20|1.0.0|Hugo Schongin|Första draft.|

## Domän

README-standarden gäller för alla "rotnivå" README-filer i D-sektionens projekt. Denna standard gäller alltså inte för mindre READMEs så som exempelvis README för specifika appar i `backend` eller för specifika sidor i `frontend`. I framtiden ska en standard även definieras för dessa, men i rådande stund finns endast en standard för projektets README-fil.

## Ordlista

Denna fil har ingen ordlista, men kräver bekantskap med termer som används inom Markdown.

Text som ska ersättas av användaren (du, läsaren) vid skrivning av en README inkapslas med hakparenteser (`[` och `]`).

## Språk och skrivstil

* Alla READMEs ska vara skrivna på engelska. 
* Alla filnamn, git-grenar, projektnamn eller liknande ska skrivas som inline-kod (omges av tecknet `` ` ``
).
* Föredra inline-kod (omges av tecknet `` ` ``
) framför kvotationstecken i alla fall, förutom vid sarkasm eller ironi. Detta på grund utav att det är tydligare och mer lättläst.
* När väldigt viktig information ska belysas görs detta genom att på en egen rad omgiven av en tom rad skriva `**Important: [INFORMATION]**`. Den här formateringen skall användas högst sparsamt.
* När en kommentar ska skrivas, eller information ska belysas men inte betonas på samma sätt som i föregående punkt, skriv på en ny rad omgiven av en tom rad `**Note**: [Information]`.
* Länkar ska vara klickbara och bör helst visa fullständig url: `[https://www.google.com](https://www.google.com)`
* Kapitaliser inte "viktig" eller betonad text. Skriv den istället i fet- eller kursiv stil.
* Sådant som kan anses ett diskret steg, eller längre kommandon ska inkapslas i ett kodblock. Använd sunt förnuft. Ibland är inline-kod enklare att läsa. Diskreta steg markeras dock enklast som kodblock. 

Om flera kommandon ska köras på en gång, skriv dessa i samma kodblock på var sin rad separerade med semikolon.   

## Sektioner 

En README ska innehålla följande sektioner i den ordning de presenteras i följande exempel: 

```
# Projektnamn

[Kort projektbeskrivning.]

## Setting up a local development environment

### Requirements

* [Punktlista med sådant som behöver finnas på ditt system för att köra projektet.]
* (Optional): [Punktlista med sådant som är bra att ha för att jobba på projektet.]

### Disclaimers

**Note**: [Nödvändig information]

### 1. [Rubrik 1]

### 2. [Rubrik 2]

## [Valfri huvudrubrik]

### 1. [Rubrik 1]

### 2. [Rubrik 2]

### 3. [Rubrik 3]

# Technologies used in this project

The following is a list of technologies (including modules and libraries) used in this project:

* [Punktlista med teknologier, bibliotek och verktyg.]

# Additional resources

You can learn more about the technologies used in this project at: 

* [Punktlista med resurser.]
```

Ett exempel på en README som i skrivande stund följer denna standard finns på [backend/README.md (branch update-readme)](https://github.com/d-sektionen/backend/blob/update-readme/README.md).

Nedan följer en förklaring gällande varje sektion: 

### Rubrik 

En README ska börja med en rubrik i h1. Rubriken bör vara introducerande eller motsvara projektets namn.

Direkt efter rubriken ska en kort beskrivning av projektets syfte och funktion finnas. Beskrivningen bör hållas så kort som möjligt.

### Setting up a local development environment

**Setting up a local development environment** förklarar hur en lokal utvecklingsmiljö konfigureras och körs.

Den här sektionen bör alltid börja med följande rubriker i h3: 

* Requirements
* Disclaimers

Följt av en godtycklig mängd numrerade rubriker med guidens huvudinnehåll i h3. Alla rubriker i guidens huvudinnehåll ska avhandla ett specifikt ämne. Föredra många korta rubriker än få stora som täcker mer än ett koncept.

### Requirements

**Requirements** listar tekniska krav för att köra projektet i formen onumrerad lista. När alla nödvändiga krav har listats kan valfria verktyg listas i formen: 

* (Optional): [Verktyg]

### Disclaimers

**Disclaimers** är en serie rader separerade av en tom rad i formen:

**Note**: [Information]

..där viktig information listas. Exempelvis förkunskapskrav, vanliga missförstånd som bör tas i åtanke under läsning av guiden, definitioner eller liknande information.

### Technologies used in this project

**Technologies used in this project** ska börja med texten `The following is a list of technologies (including modules and libraries) used in this project:`. Efter detta följer en punktlista med de språk, bibliotek och moduler/koncept som använts i projektet. Använd även här sunt förnuft gällande vad som listas.

Listan ska följa formatet: 

```
* [Språk]
    * [Bibliotek]
        * [Modul/Koncept]
* [Språk]
...
```

### Additional resources 

**Additional resources** börjar med texten `You can learn more about the technologies used in this project at:` är en punktlista med länkar till relevant dokumentation. Det är ibland rimligt att förklara vad länkarna leder till, hur man bäst läser eller använder resusrerna mm. 

Efter denna punktlista kan relevanta verktyg listas på det vis som bäst passar projektet.

## Format i h3-sektioner 

### Sektionsnumrering 

Sektioner på nivå h3 som behöver flera rubriker numreras. Numreringen är sekventiell i formatet `### [N]. [Titel]` där N är dess nummer.  

### Underrubriker (h4)

I vissa fall behöver även numrerade rubriker underrubriker. Ett exempel på när detta behövs är när något kräver olika steg för olika operativsystem. Dessa rubriker ska vara i h4.

### Listor 

Använd inte listor av något slag för att lista en serie steg som ska utföras. Det är bättre att dela upp dessa i kodblock med en förklarande text ovan eller i numrerade rubriker. Numrerade listor ska inte användas. Punktlistor får användas.

## Testa din README 

Se till att testa att stegen i din README fungerar mer än en gång. Det är inte rimligt att från minne skriva ett dokument som utvecklare ska följa blint. Om möjligt, testa på mer än ett system eller i en virtuell miljö. Be en annan utvecklare att hjälpa dig om du inte har möjlighet.

## Använd sunt förnuft 

Det här är som alla andra standards inte ett absolut regelverk, däremot ökar läsbarheten om alla projekt har en README som är formaterad på samma sätt. **En slarvigt skriven README skapar otaliga timmar av ödslad tid**, och då WebbU drivs av volontärer med begränsad tid är detta våran absolut viktigaste resurs.

En README skrivs väldigt sällan. Det är inget som skrivs varje dag. Ta dig tiden att göra så gott du kan.