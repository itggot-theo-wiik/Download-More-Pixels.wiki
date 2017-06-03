# Download More Pixels

### Vad för sida?
En sida där man kan "ladda ner mera pixlar", till och med 3D pixlar! Liknande Download more ram iden. Den ska ha en lång start sida som innehåller fördelarna med mera pixlar och de olika versionerna man kan ladda ner.

### Vilka enheter?
Den ska vara anpassad till iPhone 4 - 320 x 480 (px)

iPad - 768 x 1024 (px)

Desktop - 1020< (px)

### Skisser
Skisser finns inuti Misc mappen

## 2017-04-18
(Första lektionen så kan ej anteckna vad som gjordes förra lektionen)
### Nästa Lektion:
Börja jobba på koden, importera min template mapp som innehåller allt jag behöver och jobba därifrån.

Idag har jag funderat på vad jag ska göra och kom på att jag ska göra en slags "Hub" för en ny tab som samlar saker som klocka, väder eller en konverterare. Jag har börjat måla upp hur det ska se ut på de olika enheterna men det liknar min gamla uppgift väldigt mycket så jag får ändra hur det ser ut för de olika enheterna mer.

## 2017-04-25
### Förra lektionen gjorde jag:
Jag började med att skissa och tänka ut vad det är för hemsida jag skall göra och kom på en ide.
### Problemet blev:
Att det liknar min gamla uppgift väldigt mycket men jag gillar min ide.
### Idag ska jag:
Börja koda hemsidan och göra en liten mer unik ide.

Jag har bestämt mig för en ny ide som är en skämt sida där man kan "ladda ner mera pixlar", till och med 3D pixlar! Jag har gjort snabba skisser på de olika vyerna och har börjat med css och html filerna. Problemet under denna lektion blev att jag hade väldigt svårt att välja vilken ide jag skulle göra eftersom min första ide var för komplicerad och krävde webbserverprogrammering. Nu har jag kommit på en ide där jag kan använda de grejer jag gillade ifrån min första version men inte kräver någon webbserverprogrammering, alltså bara det visuella ifrån det jag gillade.

## 2017-04-27
### Förra lektionen gjorde jag:
Lade till en "template" med allt innehåll som man behöver för hemsidan
### Problemet blev:
Tog rätt så lång tid att skissa och få det att ändras mellan de olika vyerna
### Idag ska jag:
Koda mer på hemsidan, göra en basic version utav första sidan.

Idag har jag lagt till en header som innehåller en h1 titel där det står namnet på min hemsida, denna titel är genomskinlig vilket gör att den smälter bra in visuellt med bakgrundsfärgen. Jag hara även börjat göra korten som det står de olika versionerna man kan köpa, det innehåller en container div som håller en top, img och description div. Top diven har en bakgrundfärg och är för tillfället en tredjedel utav container diven och är där för att se snygg ut, diven som ska ha en bild i sig har en border-radius som gör att det blir en cirkel och har för tillfället en bakgrundsbild men ska ha mängden pixlar som man köper i sig. Sen sista diven som är för "descriptionen" har en lista, en unordered list som berättar fördelarna med den versionen man köper.

Jag har även gjort en div som jag kallar för "hero" och är en div som har en bakgrundsbild och en stor rubrik där det står: "Download more" i h2 och nästa rad: "PIXELS" i h1. Detta har syftet att berätta användaren vad hemsidan handlar om!

Jag försökte göra så att denna hade en parallax effekt med hjälp av internet guider men jag hade problem med det eftersom vad jag tror är att jag länkade flera jquery bibliotek, jag skall utföra ett nytt försök snart.

## 2017-04-29
### Förra lektionen gjorde jag:
En header, kort där man skall köpa produkten
### Problemet blev:
Att jag hade problem med att fixa en parallax effekt.
### Idag ska jag:
Försöka fixa parallax effekten samt en article som skall innehålla text.

Jag har lyckats med en parallax effekt som är en effekt som har en bild som rör sig i annan fart än annat innehåll, den har även en div med min "hero text" som är en h3 och h1 rubrik där det står download more pixels. Jag ville att denna text skulle vara ovan parallax effekten så jag gav diven position: absolute; och top: 0; och den är nu ovanför parallax effekten, den har även en bakgrundsfärg som är genomskinlig så den ändrar bilden bakom till en blå nyans. Jag fixade parallaxen med hjälp av materializecss som är ett bibliotek som simplificerar mycket användbar kod. I min header så la jag till en meny knapp som ser ut som windows 95 start knappen, det är en bild.

## 2017-04-30
### Förra lektionen gjorde jag:
Parallax effekt, header
### Problemet blev:
Att positionera texten över effekten
### Idag ska jag:
Skapa flera viktiga delar till sidan som en footer, "3 bra saker med mer pixlar" och javascript för det.

Jag har gjort tre div som jag kallar för "slide" som har tre olika fördelar med mera pixlar, den diven innehåller en text del som är en div med en h1 rubrik och en paragraph som säger "Click to read more", detta är på mobil sidan så då får det inte plats med så mycket och därav för att läsa mer om en grej så ska man trycka på den och det ska öppna en sida men information om den, detta gör jag med javascript som kallas då man trycker på en slide, det skickar med dess ID som används för att visa rätt sida, eftersom det finns "tre olika bra saker" där det så måste man få den man är ute efter, som sagt: den skickar med dess ID som t.ex är "one", sedan kombinerar javascript koden "#" + "readmore_" och "one", resultatet blir då #readmore_one, sedan så lägger den till klassen "display" som gör att det läggs till display: block så man ser den. För att gömma den sedan så kan man trycka på ett kryss som har ett liknande javascript kod som skickar med dess id och kombinerar flera strings för att gömma rätt grej då den lägger till klassen "hider" som gömmer den. Jag har även uppdaterat "payment plan" och den ser liknande ut. Payment plan har nu mera inte någon bild och har en ändrad header som har fått en paragraph där det står vilken upplösning som man laddnar ner, den har även en div med stilad border och skugga som får den att se ut som en windows 95 knapp, denna har en paragraph i sig med tecknet "-" som symboliserar att man kan minimera fönstret vilket man kan, detta görs med javascript och på samma sätt som förut fast istället för att gömma allt så gömmer den endast list innehållet och ändrar payment planens height till auto som gör att det endast är kvar dess header.

## 2017-05-02
### Förra lektionen gjorde jag:
Tre "slides"
### Problemet blev:
Att få en bra höjd på readmore fönstret då det inte såg bra ut
### Idag ska jag:
Mer detaljerad footer, fixa iconer
### Nästa lektion ska jag:
Mer detaljerad footer.. Read more för alla kategorier

Idag har jag fixat ikoner och dem gjordes från Windows 95 ikonerna, jag använde lagermaskar och valde ut tre ikoner och exporterade dem i 80*80px. Jag har även fixat mer ikoner till vilka kompatibla enheter det fungerar till, här använde jag även lagermaskar efter jag hade markerat ikonerna med Magic Wand tool.
Jag har också tagit bort diven med namnet slide_text padding eftersom jag placerade dem istället i mitten utav skärmen så jag la till justify-content: center; så dem skulle vara i center i x led för den hade flex-direction: row.

## 2017-05-09
### Förra lektionen gjorde jag:
Ikoner, centrade dem tre fördelarna med många pixlar
### Problemet blev:
Skulle göra en footer, tog lång tid för ikoner
### Idag ska jag:
Göra footer, read more sidorna + dess js
### Nästa lektion ska jag:
Göra färdigt tabellen som innehåller de olika versionerna man kan köpa samt den man kan ändra för ens egna version

Idag har jag skapat en tabell (table) som används för att visa det olika versionerna som man kan köpa/ladda ner. Detta kommer även användas för att man skall kunna göra egna versioner med egen mängd pixlar och width osv. Jag har även gjort en knapp som man kan trycka på för att köpa. Pixlar, den har en border som är en pixel tjock, svart färg och är prickig för att likna Windows 95 knapparna. Jag tog även bort en parallax effekt eftersom den skapade frame drops. Så vad jag gjorde var att jag gjorde den enbart till en vanlig bild och tog bort den klass som gjorde att den fick parallax effekten.

## 2017-05-16
### Förra lektionen gjorde jag:
En tabell, knapp
### Problemet blev:
Tabellen blev ful
### Idag ska jag:
Göra tabellen snygg.
### Nästa lektion ska jag:
Fortsätta med navigationen

Idag har jag skapat en div som heter start_menu, den har den klassiska bordern som de andra enheterna har. Diven har en bredd på 159 pixlar. Denna innehåller två olika divs, en som är den verticala diven som innehåller en text som är roterad för att symbolisera windows 95 stilen, jag har roterat texten med rotate. I start_menu finns det även en div som är lista utav de olika kategorierna, dem är 32px höga och har två div innuti sig, den första som innehåller en bild samt har en margin på 10px åt höger och vänster. Sedan en förklarande text bredvid åt höger. Håller man över en kategori ska den öppna flera sub-kategorier som visas.

## 2017-05-21
### Förra lektionen gjorde jag:
Början på navigering
### Problemet blev:
Rotera en text
### Idag ska jag:
Fortsätta med navigationen
### Nästa lektion ska jag:
Ändra ikonerna som visar till vilka enheter tjänsten är kompatibel med till att visas på sidan istället för under.

Jag har lagt till en div som innehåller headern och start menyn och denna används för att göra så att startmenyn alltid är rätt placerad, den har ingen specifik höjd eller bredd utan är bara viktig för att på platta och desktop vy ska vara placerad på botten utav sidan. Jag har även gjort en shutdown skärm som är 100vw bred och 100vh hög, den innehåller en bild som är apple logot och en animerad laddnings ikon, dem är placerade i mitten utav shutdown skärmen med justify-content och align-items center. Jag har även lagt till en @media då skärmen är större en 1000px. Vid detta läge så blir h1 titlarna inom artiklar större, artiklarnas bredd ändras till 75%, och får en margin på vänster på 200px.

## 2017-05-24 - 2017-05-28
### Förra lektionen gjorde jag:
Började med desktop och platta vy. Navigations baren
### Problemet blev:
Att göra så att navigationsbaren fungerade korrekt
### Idag ska jag:
Göra tabellen, ipad och desktop vy
### Nästa lektion ska jag:
text

**De tre fördelarna med flera pixlar för ipad och desktop**
***
* Då skärmen blir anpassad för plattor så göms de gamla divsen vid namn "slide" och då visas...
* Då gömmer den den bit där texten stog och visar sedan istället en ny div inuti denna samma div som har all text i sig istället för att man skall trycka på dem eftersom det är en större skärm och det får plats allt
* Den innehåller en rubrik och en paragraph, och den diven som håller bilden och denna text ändrar det hållet den är positionerad med flexbox. Så den blir positionerad som en row


**Start skärmen**
***
* För desktop så göms parallax effekten och istället ändras text behållar (behållaren...) till höjden 100vh samt att den får en rosa bakgrund.
* Text be behållaren får en bild bakgrund som jag planerar på att slumpa då man startar sidan.
* Med javascript så har jag gjort så att om man skrollar ner (över 2 pixlar) så kommer text behållar behållaren få en höjd på 40vh istället så det skapar en cool effekt, denna blir vanlig storlek då man skrollar högst upp. Problemet med detta som jag inte har löst är att om man har skrollat ner och ändrat höjden, sedan går till ipad vy så existerar den fortfarande samt ser konstig ut. Detta är något jag skall lösa med javascript.

**Payment plan**
***
* Vid desktop vy så får den en rosa bakgrund samt en padding på toppen och en margin.

## 2017-05-28
### Förra lektionen gjorde jag:
Start skärm animation, "bulletpoints"
### Problemet blev:
Headern hade en osynlig width på 100% som gjorde att man inte kunde trycka på skärmen.
### Idag ska jag:
Göra färdigt tabellen
### Nästa lektion ska jag:
Finslip + tabellen + download sidan

Denna lektion så gjorde jag början på den sida där man laddar ner pixlar, jag fortsätta med den virtuella mobilen och gav den mått osv. Jag gjorde så att toppen och botten av telefonen var 50px höga och gav dem olika färger för att dem skulle gå att separera då man kollade på dem

## 2017-05-28 - 2017-05-02
### Förra lektionen gjorde jag:
Fortsatte med "mobilen" där man laddar ner pixlar.
### Problemet blev:
En border stack ut där jag inte ville att den skulle vara
### Idag ska jag:
Göra download sidan bättre finslipa

**Slumpad färg på start sidan**
***
* Efter sidan laddas så slumpas det ett tal mellan noll och 1, är talet högre än 0 men mindre än 0.33 så lägger den till en klass till hero_text_container som är en bakgrundsfärg, detta syns endast på desktop. Är talet större än 0.33 och mindre än 0.66 blir det en annan färg och är det högre än 0.66 så har den kvar sin rosa färg.

**Pris räknare**
***
* Denna del bygger nästan enbart på JS, så jag visar flödeschemat.
* Den bygger på flera delar, första delen ger variabler värdet 0.
* ![On Start](https://lh4.googleusercontent.com/fX4CG7RTeoGmvajWs6pKghM2ww_YxlGwHXUEqzRPe3kQLMfZ_iCSbiefBr-LuMyrWwNA5o7OpzJQpxg=w1920-h901-rw)
* Då man trycker på en knapp som skickar med dess id. T.ex _width_1, 1 här symboliserar ettan att det är den billigaste versionen och startar då prisräknar funktion som returnerar ett värde på width_price eftersom id't som skickades med hade width i namnet
* ![Pris Räknare](https://lh6.googleusercontent.com/DsM2IooxD9WRcWb4WraDqreR0WXC0c5wqflZci2qQlprlunT47julJUXx0YRkhuboipHIkCeYD8Zk_s=w1920-h901-rw)

**Markera färg på tabellen**
***
* Denna del bygger nästan enbart på JS, så jag visar flödeschemat.
* Allt på en rad som är markerat blir av markerade och enbart den som trycktes senast kommer vara markerad
* ![table highlighter](https://lh3.googleusercontent.com/NjTTPeytHhHgzENIa539QlROu2Y-ZUrvgXicNfwc3FLqzYBTUbR1d6LPvojiHNAFNQrmI70tS2uEWd0=w1920-h901-rw)

**Download Sidan**
***
* Denna sida har en mobil telefon, som visar dem pixlar man laddar ner. Först är det en container som är 100vh i höjden och 100% bredd och denna har en bakgrundsfärg, denna inhåller 2 div's och är positionerade med flex, och hållet column. Den första är "headern/nav" där det står en text "Back" samt en google ikon som pekar tillbaka, dessa är positionerade åt vänster och denna div har en padding på toppen samt på vänster så texten inte nuddar kanten. Under denna div så är det en container som är 100% höjd, alltså resten utav 100vh där headern inte är. Denna har innehåll som är positionerat i mitten och den div som är i mitten innehåller tre div. Den försa är toppen på en visuell mobil telefon som innehåller en div som är en "högtalare" på telefonen. Den diven har en bredd som är ungefär 50% utav telefonens tops bredd, den har också en border radious på 50px så den blir helt avrundat på kanterna. Sedan ovanför top containern är mobilens "skärm" som har en border på höger och vänster kant, som är svart, solid och 10px bred. Inuti denna är den en behållare som har en google ikon i sig samt en text där det står start download, denna har en margin på toppen för att få den positionerad i center. Jag använde inte mig utav flexbox för att centra den eftersom i denna kommer det "pixlar" då man laddar ner dem och dem ville jag inte skulle vara centrade. Sista diven som finns i mobilen är botten, som har en div som är en "knapp", den har en bredd och höjd på 30px och en border radious för att få den rund. Då sidan når ipad så blir bredden och höjden större på telefonen och högtalaren blir en cirkel istället och blir istället en "kamera". I desktop så försvinner kameran och bredden på telefonen blir mycket bredare och blir nu en dator skärm.
* När den har laddat ner alla pixlar så kommer det upp en "blå skärm" som är en div som är positionerad med fixed och placerad över allt annat, denna existerar i ungefär 7 sekunder sedan refreshas sidan. Denna innehåller simpel text bara, en titel som har en bakgrunds färg som är grå och texten är blå, denna är i mitten. En paragraph med all varingstext, och en till paragraph som är på botten och också i mitten.