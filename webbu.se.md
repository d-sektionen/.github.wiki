# Webbu.se

Hemsidan används för att beskriva vilka vi är på WebbU och vad vi gör

## Köra koden

### Lokalt

För att kör sidan lokalt kan man använda sig av Jekyll eftersom att det beter sig liknande till
github pages. Flaggan `-l` används för att göra så att jekyll kör med livereload för att göra
utvecklingen snabbare.

```bash
jekyll serve -l
```

### Production

I produktion körs sidan med hjälp av Github Pages som tittar på `main`-branchen och serverar den på
[https://webbu.se]. Detta har små problem med att användare kan till exempel gå in på
[https://webbu.se/README.md] och läsa intern utvecklardokumentation.
