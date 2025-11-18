D-cide 2 lyftes under WebbUs kodstuga 17e november 2025 som en milestone inför vintermötet i februari. Planen är att i tydliga steg utveckla en kandidat som sedan kan byggas ut till nya medlemssidor och en ny backend. Av denna anledning utsattes en projektgrupp för att producera en tydlig roadmap och standarder inför projektet.

## Frontend
### Förslag Malte 17/11
Frontenden bör fortsatt vara en SPA då den involverar stora mängder dynamisk data som ej bör cacheas av frontenden. I praktiken behövs inget framework men NextJS borde användas för att hålla samma standard som [[new.d-sektionen.se]]. TypeScript bör användas. ESLint och Prettier bör användas med tydliga GitHub-workflows för att påtvinga linting och formatting. PostCSS-moduler räcker till styling, men ett stilspråk bör tas fram i formen av CSS-variabler. SWR är bra för att synkronisera data, men bör användas främst genom wrapper-hooks. Docker-compose bör användas som dev-miljö så att det räcker med `docker compose up` för att få igång en lokal miljö med rimliga defaults.

## Backend
### Förslag Malte 17/11
Jag har inte superstarka åsikter kring backenden, dock tror jag det är viktigt att fokusera på att hålla backend-apit så enkelt som möjligt så det blir mindre att lära sig. I mitt huvud innebär detta ett barebones HTTP bibliotek - fördelaktigen Express (TypeScript) eller FastAPI (Python). Viktigt att stabil type hinting, opinionated auto-formatting och linting finns tillgänglig precis som för frontenden. Migration kan göras med exempelvis umzug eller dbmate och jag tycker vi i grunden bara kör rena SQL-statements med wrapper-funktioner som ger rätt typer, en ORM känns som overhead med den typen av queries vi vill göra. Vi måste också sätta upp en standard för hur api-routes ska se ut, tror SWR föredrar att man inte använder querystrings till APIt utan kör t.ex `/api/events/1` istället för `/api/events?id=1`; väljer vi att använda querystrings får vi etablera att vi använder till exempel `qs`-bibliotekets syntax. Docker-compose bör användas som dev-miljö så att det räcker med `docker compose up` för att få igång en lokal miljö med rimliga defaults.

### Förslag Otto 18/11
Jag håller för det mesta med Malte om att en FastAPI backend skulle passa bra men jag skulle vilja se strikt linting och typechecking med ruff och based-pyright (eller MyPy) samt att kräva att alla funktioner har docstrings. Detta kan vi göra med github action och pre-commit. Det är välldigt svårt att förstå vad vissa funktioner gör på backenden idag och detta skulle förhoppningsvis hjälpa med det

Asyncpg verkar vara ett bra bibliotek för att interagera med postgres från Python men jag vet inte vad som skulle användas för migrations, kanske bara ett externt verktyg som är obundet till Python?

Typescript har bättre typechecking än vad som går att åstakomma med hjälp av Python, men då så blir väl frågan om vi bara ska använda NextJS för fullstack?