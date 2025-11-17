D-cide 2 lyftes under WebbUs kodstuga 17e november 2025 som en milestone inför vintermötet i februari. Planen är att i tydliga steg utveckla en kandidat som sedan kan byggas ut till nya medlemssidor och en ny backend. Av denna anledning utsattes en projektgrupp för att producera en tydlig roadmap och standarder inför projektet.

## Frontend
### Förslag Malte 17/11
Frontenden bör fortsatt vara en SPA då den involverar stora mängder dynamisk data som ej bör cacheas av frontenden. I praktiken behövs inget framework men NextJS borde användas för att hålla samma standard som [[new.d-sektionen.se]]. TypeScript bör användas. ESLint och Prettier bör användas med tydliga GitHub-workflows för att påtvinga linting och formatting. PostCSS-moduler räcker till styling, men ett stilspråk bör tas fram i formen av CSS-variabler. SWR är bra för att synkronisera data, men bör användas främst genom wrapper-hooks.

## Backend
### Förslag Malte 17/11
Jag har inte superstarka åsikter kring backenden, dock tror jag det är viktigt att fokusera på att hålla backend-apit så enkelt som möjligt. I mitt huvud innebär detta ett barebones HTTP bibliotek - fördelaktigen Express (TypeScript) eller FastAPI (Python). Viktigt att stabil type hinting, opinionated auto-formatting och linting finns tillgänglig precis som för frontenden. Migration kan göras med exempelvis umzug eller dbmate. Vi måste också sätta upp en standard för hur api-routes ska se ut, tror SWR föredrar att man inte använder searchparams till APIt utan kör t.ex `/api/events/1` istället för `/api/events?id=1`. 