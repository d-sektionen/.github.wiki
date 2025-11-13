Wikistandarden finns för att standardisera språket och användandet av Markdown i wikin.

## Versionshistorik

| Datum      | Version | Namn        | Beskrivning                         |
| ---------- | ------- | ----------- | ----------------------------------- |
| 2025-11-13 | 1.0.0   | Malte Klüft | Första versionen av Wikistandarden. |

## Domän

Wikistandarden gäller alla sidor på wikin utom [[standarden för standarder|Standard för standarder]]
och sig själv.

## Ordlista

Denna standard har ingen ordlista.

## Språk

På wikin används svenska som huvudspråk, med undantag för tekniska begrepp som inte har någon tydlig
svensk översättning eller begrepp som kan orsaka förvirring ifall de översätts. I wikin är målet att
följa
[Myndigheternas språkregler](https://www.isof.se/download/18.17dda5f1791cdbd2873a99/1620030264840/Mynd-skrivreg2014-1.pdf)
som bör användas i huvudsak som handbok (och alltså inte läsas från pärm-till-pärm, läs dock gärna
igenom innehållsförteckningen då mycket bra information finns där). Har man inte tid att kolla i den
finns en
[kortare version](https://www.isof.se/download/18.17dda5f1791cdbd2873a99/1620030264840/Mynd-skrivreg2014-1.pdf).

## Punktlistor

### Markörer till numrerade listor

I Markdown finns möjligheten att fritt redigera markörer till numrerade listor, därför finns
anledning att standardisera hur dessa används.

Markörer ska öka inkrementellt, utöver det ska inga siffror ignoreras.

```
1.
2.           ✅️ OK
3.
```

```
1.
3.           ❌️ Ej OK
4.
```

I underlistor är det tillåtet att fortsätta inkrementellt, eller att börja från 1, men inte tillåtet
att blanda de två alternativen.

```
1.
2.
3.          ✅️ OK
  4.
  5.
6.
```

```
1.
2.
3.          ✅️ OK
  1.
  2.
4.
```

```
1.
2.
3.          ❌️ Ej OK
  4.
  5.
4.
```

### Numrerade och onumrerade listor

En numrerad lista får vara underlista till en onumrerad lista, och vice versa. I underlistor där en
numrerad lista är en underlista till en onumrerad lista måste den numrerade listan börja från 1.

```
1.
2.
  -          ✅️ OK
  -
3.
```

```
-
-
  1.         ✅️ OK
  2.
-
```

```
-
-
  3.         ❌️ Ej OK
  4.
-
```

```
1.
2.
  -          ❌️ Ej OK
  -
5.
```

### Meningsindelning i punktlistor

Punktlistors meningsindelning bör hanteras enligt punkt 3.9.5 i
[Myndigheternas språkregler](https://www.isof.se/download/18.17dda5f1791cdbd2873a99/1620030264840/Mynd-skrivreg2014-1.pdf),
alltså att varje lista antingen introduceras med kolon följt av hela meningar

```md
Ledningsgruppen beslutade följande:

- Myndigheten fastställer den nya avgiftsmodellen.
- Anna Björk, personalchef, upphandlar ny leverantör av företagshälsovård.
- Kaj Andersson, kanslichef, utses till biträdande generaldirektör.
```

eller att hela listan är en mening.

```md
Ledningsgruppen beslutade att

- fastställa den nya avgiftsmodellen
- upphandla en ny leverantör av företagshälsovård
- utse kanslichefen till biträdande generaldirektör.
```

### Punktlistor med rubriker

En punktlista med rubriker bör följa formatet

```md
- **Rubrik:** Innehåll.
```

## Bilder

Använd `<img>`-HTML-taggar för att rendera bilder med specifik bredd och sätt `height="auto"`.
Rimliga storlekar är 200 för en liten bild, 400 för en mellanstor bild och 600 för en stor bild, men
full bredd är tillåtet i särskilda fall. Undvik att göra bilder större än de behöver vara.

Alla bilder ska ha en undertext i formen av en kursiv rad under bilden, som kort beskriver vad
bilden innehåller eller hur den är relevant till texten.

<img src="https://github.com/user-attachments/assets/483f8b0c-f883-48d2-a589-316e1d5638f5" width="200" height="auto">

_Katten ger tumme upp eftersom bilden har en passande undertext._

Ifall bilden refereras i texten kan det även vara användbart att numrera bilden.

<img src="https://static.wikia.nocookie.net/silly-cat/images/f/fa/Ohmygos.png/revision/latest" width="200" height="auto">

_Figur 1: Katten är glad eftersom den har blivit numrerad._
