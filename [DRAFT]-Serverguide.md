*WebbUs serverguide — Hur använder man server för webbprojekt?*

## Versionshistorik
| Datum | Version | Namn | Kommentar |
|-------|---------|------|-----------|
| 2024-06-23 | 1.0 | William Minidis, Andreas Blomqvist, Olle Mineur | Första versionen. Lagt in basic om Docker, Portainer och att driftsätta. |
| 2024-09-30 | 1.1 | William Minidis | Uppdaterade förutsättningar kapitlet. |
| 2025-11-10 | 1.2 | Malte Klüft | Flyttade informationen till nya wikit. Fixade en del formatering och uppdaterade information om verktyg. |

## Bakgrundsinfo
Det här dokumentet är en guide till hur man använder D-sektionens server för att sätta upp och hantera ett utskotts webbtjänster. Servern kör [Docker](https://www.docker.com/) och [Portainer](https://www.portainer.io/) för att underlätta driftsättning samt för att underhålla dem. Eftersom du inte är ensam på servern är det viktigt att respektera de andra utskotten—följande riktlinje är bra att förhålla sig till: Om du ser något som ser konstigt ut eller som du tror du inte bör se, skriv till oss.

## Förutsättningar
Alla utskott har varsin Linux-användare som de kan använda på servern. Med detta konto kan man etablera en ssh tunnel för att komma åt Portainer där man får ett personligt konto som är med i de utskott man tillhör. Med hjälp av denna grupp så begränsas vilka tjänster man har tillgång till i Portainer-gränssnittet. 

När man skapar tjänster med Docker och Portainer så vill man säkert spara filer utanför Docker-containern så de bibehålls över flera deployments. Helst ska man använda volume-mounts men ibland behövs bind-mounts. Dessa lägger man under `/home/utskott/<utskott_namn>/<tjänst_namn>`, t.ex. `/home/utskott/dlan/dlan-frontend` för D-LANs frontend project. Här kan det vara bra att mappa static filer, media filer eller configurations filer man vill spara utanför sin Docker-image.

Det förutsätts slutligen att man exponerar sin webbtjänst över en port på ipn `0.0.0.0` som vi sedan pekar Nginx webbservern mot. Vilken port du ska använda får du av WebbU. Man kan få sina static/media filer mappade direct till Nginx men inte mer än så.

## Skapa webbtjänst
Här beskrivs hur man skapar en webbtjänst på d-sektionens server. Det antas att alla förutsättningar möts som beskrivs i [2. Förutsättningar](#2. Förutsättningar). 

*TODO…*

## Docker
Som standard används Docker till alla projekt, särskilt i produktionsmiljö. Detta är för att på tidigare servrar har det uppstått kaos när det inte har använts. Det ska krävas en speciellt bra anledning för att inte köra projektet i docker.

[Läs mer om Docker](https://docs.docker.com/engine/)

### Docker-verktyg
Här under kommer det att finnas förklaringar på ord som uppkommer i denna text gällande Docker:
- **Container:** Ett inkapslat Linux-system som används för att köra programvara. Container-system fungerar likadant på alla operativsystem och öppnar endast portar eller mappar som beskrivs vid start. Container-system är viktiga för att se till att versioner och krav uppehålls då många program körs samtidigt.
- **Image:** En image beskriver hur Linux-systemet som en container kör är uppbyggt. Det går självklart att konfigurera containers när de kör, men ifall containern måste tas bort eller skapas om från grunden tjänar man på att baka in så mycket konfiguration man kan i imagen. Images byggs rad för rad med Dockerfile-filer. [Läs mer om Docker-bilder](https://docs.docker.com/build/).
- **Docker Compose:** Ett verktyg som konfigurerar en grupp container-system, till exempel vilka bilder de baseras på, hur de körs, vilka portar som är tillgängliga utifrån varje container och vad som händer om en container kraschar. Compose är praktiskt för att sammankoppla t.ex en backend, en databas och en frontend. Docker compose använder YAML som konfigurationsspråk. [Läs mer om Docker Compose](https://docs.docker.com/compose/).
- **Docker Hub:** Samlings-sida för förproducerade Docker-bilder. Här finns ett stort sortiment av olika program i ett stort registry för Docker-bilder. På DockerHub hittar man bilder som man kan utgå ifrån, exempelvis en färdig databas bild för Postgres-databaser eller en bild installerad med Ubuntu. [Läs mer om Docker Hub](https://hub.docker.com/)

### Sektionens egna Docker-register
För att underlätta startandet och underhållandet av webbtjänster använder sektionen ett eget docker-registry som liknar Docker Hub. Har du byggt egna Docker-images är det praktiskt att ladda upp dem till sektionens registry och peka Portainer till den uppladdade imagen. Användandet av registryt är helt frivilligt eftersom Portainer ägen stödjer Docker Hub och tarballs för images.

#### Inloggning till registret
Innan det är möjligt att komma åt registret krävs det att du loggar in. Inloggningsdetaljer får du av webmaster och kan komma att ändras under året. När du är redo så kör du följande kommando och följer instruktionerna för att logga in.
```sh
docker login https://registry.d-sektionen.se
```
Ifall docker varnar om ett okrypterat lösenord rekommenderar vi starkt att lösa det problemet. Lösningen beror på plattform och behandlas därför inte i guiden, det går att fråga DeepSeek eller ChatGPT ifall du behöver hjälp.

#### Att bygga en image
Innan en Docker-image kan laddas upp på registret måste den byggas med registret som mål. Det gör du lokalt genom att peka docker till en mapp där en Dockerfile-fil finns, samt en url till registryt. Undvik att inkludera hemligheter i bilden, använd istället en .env fil eller ignorera hemliga filer med en .dockerignore-fil.
```sh
docker build -t registry.d-sektionen.se/<projektets-namn>:<tagg> .
```
Vanligtvis används `production` och `development` som taggar för produktions- och utvecklingsmiljöer, men du får tagga hur du vill. Det finns begränsat med minne på registryt så undvik gärna att skapa för många olika taggar.

#### Att pusha en bild till registryt
När du byggt din bild måste den pushas till registryt för att kunna användas, du måste vara kopplad till internet och inloggad i docker för att göra detta.
```sh
docker push registry.d-sektionen.se/<projektets-namn>:<tagg>
```
Ofta kan du använda tabb-knappen i terminalen för att automatiskt hitta rätt namn och tagg.
## Portainer
### Åtkomst till Portainer-gränssnittet
### Gränssnittets innehåll
### Driftsättning av nya tjänster
