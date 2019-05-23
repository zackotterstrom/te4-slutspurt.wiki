Welcome to the te4-slutspurt wiki!


## 24 April

### Vad har du gjort?
Idag har jag börjat med kompletteringsuppgiften. Jag har nästan tagit mig an första uppgiften som att skapa en webbsida som är sårbar för SQL-injection och XSS

### Vad har du lärt dig?
Jag har inte lärt mig så mycket. Har mer fräschat upp minnet från kursen Webbserverprogrammering 1. 

### Vad förstod du inte / Vilka frågor har du inte fått svar på?
Hur man skriver funktionen för att göra en INSERT till databasen. Enligt w3schools har jag rätt syntax men jag får felmeddelandet "SQLite3::SQLException at /new_item -- no such column: dogs". Har tagit hjälp av andra men ingen lycka. Behöver kolla detta med lärare. 

### Vad vill du lära dig mer om?
XSS går att göra på många sätt. Hade varit intressant hur man göra det. 


## 26 April

### Vad har du gjort?
Kompletteringsuppgift. Har fixat så att jag kan lägga till användare i databasen via min webbsida. 

### Vad har du lärt dig?
Mycket som fräschas upp. 

Objektorienterad webbsida => använd en config.ru fil och kör 'bundle' och sedan 'bundle exec rackup' i CLI.

Params är en grej. 

Layout.erb fil är en grej där man kan skriva '<%= yield %>' för att få en sorts mall.

### Vad förstod du inte / Vilka frågor har du inte fått svar på?
Varför jag får felmeddelandet "database is locked" när jag försöker göra en SQL injection.

### Vad vill du lära dig mer om?

## 29 April

### Vad har du gjort?
Kompletteringsuppgift. Gjorde "klart" SQL-injection med en sqlite-databas, vilket inte var det jag skulle göra (SHIT!). Jag håller nu på att lära mig hur Postgresql fungerar, samt docker (HELVETE). Kul att lära sig nya grejer men det kom lite oförväntat. Nu är jag lite orolig över tidsbrist. 

### Vad har du lärt dig?
Vad docker är, lite hur docker fungerar. Still learning. 

### Vad förstod du inte / Vilka frågor har du inte fått svar på?
Många frågor kvar gällande Postgresql tillsammans med docker men förhoppningsvis så kommer det snart med hjälp av folk runt om. Just nu har jag fastnat på att skapa en tabell med en ruby-fil och populera den med data som jag sedan ska använda på sidan.

### Vad vill du lära dig mer om?
Hur Postgresql fungerar med docker. Det verkar smidigt när det väl fungerar, men tills dess så kommer jag ha huvudvärk av all ny information som tas in (YAY!).

## 3 Maj

### Vad har du gjort?
Kompletteringsuppgift och presentation. Använder mig just nu av lokal postgres. Har nästan blivit klar med inledningen av min presentation också. 

### Vad har du lärt dig?


### Vad förstod du inte / Vilka frågor har du inte fått svar på?
Sitter just nu med ett felmeddelande när jag försöker göra något med databasen via min app. Felmeddelandet lyder "Sequel::DatabaseConnectionError - PG::ConnectionBad: FATAL:  role "postgres" does not exist".

### Vad vill du lära dig mer om?


## 13 Maj

### Vad har du gjort?
Kompletteringsuppgift. Gjort om SQL injection med rätt databas. 

### Vad har du lärt dig?
Hashar. Och grejer. 

### Vad förstod du inte / Vilka frågor har du inte fått svar på?


### Vad vill du lära dig mer om?


## 14 Maj

### Vad har du gjort?
Kompletteringsuppgift. Börjat med att göra ett kommentarsfält som är känslig för XSS.

### Vad har du lärt dig?
Syntax är ett helvete.

### Vad förstod du inte / Vilka frågor har du inte fått svar på?
Varför har jag inte rätt syntax? Jag vet att jag har missat något och att det är egentligen jag som är korkad, men tills dess så är det datorn som är korkad.  

### Vad vill du lära dig mer om?
erb. Vad det finns för funktioner man kan leka med. 


## 15 Maj

### Vad har du gjort?
Kompletteringsuppgift. Jag har nu fixat kommentarsfält som är känslig för XSS. Jag har även börjat med det säkra kommentarsfältet med behöver hjälp med det.

### Vad har du lärt dig?
Håll koll på vilka variabler jag använder. Blivit duktigare på att felsöka och läsa felmeddelanden. 

### Vad förstod du inte / Vilka frågor har du inte fått svar på?
Jag förstår inte hur man kan skydda för XSS. Det finns några svar på stackoverflow som ger 3 lösningar som inte fungerar. Kanske för att det endast fungerar med Rails. Jag får förhoppningsvis svar på det imorgon. 

### Vad vill du lära dig mer om?
i18n, hur man inplementerar ORM. 


## 16 Maj

### Vad har du gjort?
Kompletteringsuppgift. Jag har nu fixat kommentarsfält som är okänslig för XSS. Implementerat i18n på about sidan. Börjat med att göra ett custom ORM. 

### Vad har du lärt dig?
ORM är en väldigt bra grej. Även hur man implementerar i18n. 

### Vad förstod du inte / Vilka frågor har du inte fått svar på?
Mycket tankespridd med all ny information men jag får ge det tid för att det ska landa. 

### Vad vill du lära dig mer om?
ORM <3


## 17 Maj

### Vad har du gjort?
Kompletteringsuppgift. Jag har fortsatt med att utveckla custom ORM. 

### Vad har du lärt dig?
Webbsidors egna sökfunktioner brukar vara kassa.

### Vad förstod du inte / Vilka frågor har du inte fått svar på?
När man använder en instans metod. 

### Vad vill du lära dig mer om?
Custom ORM. 


## 22 Maj

### Vad har du gjort?
Kompletteringsuppgift. Jag har fortsatt med att utveckla custom ORM. Mer detaljerat har jag lyckats kunna outputta på sinatra-appen alla kommentarer som är lagrade i databasen. 

### Vad har du lärt dig?
Fått bättre grepp om hur ORM fungerar.

### Vad förstod du inte / Vilka frågor har du inte fått svar på?
När man använder en instans metod. 

### Vad vill du lära dig mer om?
Custom ORM. 


## 23 Maj

### Vad har du gjort?
Kompletteringsuppgift. Jag har fortsatt med att utveckla custom ORM. Jag är nära på att ha lagt till en generell insert-metod.

### Vad har du lärt dig?
Fått bättre grepp om hur ORM fungerar.

### Vad förstod du inte / Vilka frågor har du inte fått svar på?

### Vad vill du lära dig mer om?
Custom ORM. 