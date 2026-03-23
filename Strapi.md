Strapi är en innehållshanterare främst för webbsidor men även teoretiskt sett för andra typer av
tjänster.

# Koncept

## Datatyper

### Kollektionstyper

En kollektion är en samling inlägg som följer ett visst mönster definierat i Content-Type byggaren.
Kollektioner är den huvudsakliga formen av innehåll i Strapi och bygger upp det mesta som går att
ändra på.

### Enstaka typer

En enstaka typ följer precis som för kollektionstyper ett definierat mönster, en enstaka typ kan
dock endast ha ett inlägg. Enstaka typer är vanliga för t.ex navigationsmenyer, global
sidinformation, o.s.v.

### Komponenter

En komponent är en fördefinerat mönster av innehåll som lever inuti en kollektionstyp eller en
enstaka typ. Ofta används dessa för att skribenter ska kunna skapa flera kopior av samma mönster,
t.ex i gallerier.

### Block & dynamiska fält

Ett dynamiskt fält är en yta där ett antal olika komponenter kan placeras i vilken ordning som
helst, detta ger bredare möjligheter till skribenter som redigerar innehållet att flytta på och
lägga till nya komponenter. Ett vanligt förekommande användningsområde för dynamiska fält är i form
av block-mönster, där delar av en webbsida definieras av diskreta byggstenar som redigerare kan byta
plats på, skapa, ändra och ta bort - men inte göra stil eller formatändringar i.
