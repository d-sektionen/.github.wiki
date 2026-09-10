Backendprojektet hanterar D-sektionens data och erbjuder en API för de andra projekten på sektionen att interagera med, främst [[medlemstjänsten|medlem.d-sektionen.se]].

Projektet är byggt med Python och ramverket [Django](https://www.djangoproject.com/). I en utvecklingsmiljö används en lokal SQLite-databas medan i produktion används en Postgres-databas.

# Utveckling

## Förutsättningar

Python 3.12 eller nyare krävs för att köra projektet. För att checka din Python-version kan du köra följande:

```sh
python3 --version
```

> [!NOTE]
> Wikin och projektet i allmänt tar för givet en viss bekantskap med Python och Django samt Django REST-framework. Det kan vara en bra idé att bekanta sig med dessa teknologier innan du dyker in i kodbasen. Användbara länkar finns i botten av denna artikel.

## Snabbstart

> [!NOTE]
> While it is possible to run the development server without using Docker, this is not advised. Further down are instructions on how to set it up locally without docker.

### Miljövariabler

Sakta i backarna! Några miljövariabler krävs innan du kan starta projektet:

Döp om/kopiera `.env.sample` till `.env`:

```sh
mv .env.sample .env
```

..och öppna den nya filen i en texteditor.

De följande variablerna måste vara satta:

```sh
CLIENT_ID=
CLIENT_SECRET=
LIU_TENANT_ID=
```

Dessa värden skapas av LiU och ska inte läckas. Du får tillgång till dem från din Webmaster eller någon annan i WebbU.

För att enkelt kunna logga in på adminpanelen senare är det dessutom en bra idé att sätta `SUPERUSER_USERNAME` och `SUPERUSER_EMAIL` innan du startar servern första gången.

```sh
SUPERUSER_USERNAME=liuid123
SUPERUSER_EMAIL=liuid123@student.liu.se
```

Genom att sätta dessa skapas ett superuser-konto som du kan komma åt genom att logga in med ditt LiU ID. Det går dock _inte_ att logga in i detta kontot med hjälp av lösenord, för att tillåta det krävs att du skapar kontot manuellt.

### Starta servern

Projektet använder Docker Compose för att spinna upp databasen och själva Django-projektet, samt några andra småtjänster. Efter att du satt variablerna i `.env` filen, kör följande:

```sh
docker compose up
```

> [!TIP]
> Ifall du använder MacOS, kolla in <https://stackoverflow.com/a/53310545/9966843>

Servern ska nu köras på <http://127.0.0.1:8000>. Om du navigerar till URL:en ska den kasta en 404-error och visa en lista på tillgängliga API-rutter om allt fungerar som det ska. Om detta inte händer har någonting gått snett.

Compose fortsätter köra även om du stänger ditt terminalfönster, så för att dra ner alltihopa kan du använda:

```sh
docker compose down
```

Om du dessutom vill rensa all data (volymer), lägg till `-v` flaggan:

```sh
docker compose down -v
```

## Migrationer

### Köra migrationer

Databasmigrationer kan köras med:

```sh
docker compose exec backend python manage.py migrate
```

> `docker compose exec` används för att köra kommandon innuti den körande Docker-containern.

Detta kommer att migrera tabellerna (modellerna) i databasen till deras senaste versioner, eller skapa en ny databas om den inte finns än. 

Migrationer körs automatiskt när containern startas, så du behöver sällan köra kommandot manuellt.

### Skapa migrationer

Efter att du gjort ändringar i modellerna krävs det att du skapar en migration för att uppdatera databasen. Django kan automatiskt generera dessa genom att du kör följande:

```sh
docker compose exec backend python manage.py makemigrations
```

Du kan sedan applicera migrationen genom att köra kommandot från det tidigare kapitlet, eller genom att starta om servern.

## Adminpanelen

Django har en inbyggd adminpanel där man kan inspektera och redigera databasen. Panelen används i produktion av exempelvis Werk för att hantera de bokningsbara föremålen, men är även mycket användbar under utveckling.

Adminpanelen ligger på <http://localhost:8000/admin> och kräver inloggning. 

### Inloggning med LiU ID

Om du följde "Snabbstart"-guiden och satt ditt LiU ID i miljövariablerna kan du använda en lokal instans av medlemssidans frontend för att enkelt logga in med hjälp av ditt LiU ID.

Instruktioner för att sätta upp medlemssidan finns på [[wikisidan|medlem.d-sektionen.se]]. Logga helt enkelt in där och navigera tillbaka till adminpanelen. Efter det borde du ha tillgång och bli inloggad automatiskt.

### Inloggning med lösenord

Docker Compose-filen är i nuläget inte uppsatt för att skapa superuser-användare med lösenord. Detta innebär att du måste skapa ett konto för dig själv manuellt innan du kan logga in. Kör följande:

```sh
docker compose exec backend python manage.py createsuperuser
```

Django kommer fråga dig om diverse uppgifter. Samtliga fält kan lämnas blanka förutom ditt lösenord. Om inget användarnamn sätts det automatiskt sättas till "root".

## Setting up a local development environment (Without docker)

### Setup and activate the virtual environment

#### Linux/Mac

```sh
python3 -m venv .venv
source .venv/bin/activate
```

#### Windows

Open Powershell as Administer. This only needs to be run once per computer.

```
set-executionpolicy remotesigned
```

In repository root folder

```
python -m venv .venv
.venv/Scripts/activate
```

**Note: All the following commands assume that you have activated the
virtual environment using `source .venv/bin/activate` in your terminal.**

Then install the needed Python dependencies:

```sh
pip install -r requirements.development.txt
```

**Optional but recommended:** Install pre-commit hooks using (linting, formatting, etc):

```
pre-commit install
```

## Starting the server

Once all the setup is completed, you can run the server with the following command.
```
python manage.py runserver
```

For the frontend, see <https://github.com/d-sektionen/medlem>.

# Additional resources

You can learn more about the technologies used in this project at: 

* [docs.djangoproject.com](https://docs.djangoproject.com)
* [www.django-rest-framework.org](https://www.django-rest-framework.org)
* [docs.docker.com](https://docs.docker.com)
