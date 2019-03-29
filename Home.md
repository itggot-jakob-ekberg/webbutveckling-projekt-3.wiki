Welcome to the webbutveckling-projekt-3 wiki!

Vad blev jag stoltast över?
Jag gillade min ide som jag hade på min skiss. Jag tycker den såg väldigt "clean" och proffsig ut. Men det var svårt att återskapa samma känsla på min verkliga version. 

Vad var svårast?
Att centrera saker. Detta var nog det som tog mest tid för mig i början och det känns som jag slösade väldigt mycket tid på detta. Det är en sak som jag har gjort många gånger innan och gjorde mig väldigt frustrerad när det inte fungerade på alla sätt jag än gjorde. Nu tycker jag inte det var så svårt då jag använder en annan metod nu (margins) men just då tyckte jag det var svårt. Det är lite tråkigt för detta är en sån basic del som jag bara har glömt helt enkelt.

Vilka förbättringar kan du göra?
Jag kan försöka göra den lite mer som min skiss. Jag behöver några fler "seperators" lite här och var, samt ändra typsnitten på de flesta texter så man får lite kontrast i texter och göra det snyggare. Jag skulle kanske ändra lite på min design också och kanske lägga till någon fin matchande bakgrunds bild på frammsidan, eftersom den ser lite tråkig ut i nu på slutet när jag kollar på den lite mer noggrant.

# 2019-03-29
Vad har jag gjort?
Jag har redigerat bilder som jag har på min första sidorna. Jag lade till en liten skylt där det står 30%, och en där det står "buy 3 for the price of 6!".Jag har anpassat grid till desktop på produkt sidan, samt på de tre sidorna för varje bild. När jag anpassade mitt grid för de tre sidorna för varje bild, så var det alltid 3 kolumner när det stod att jag skulle ha 2. Detta var pga min seperator och min titel hade grid-column: span 3; vilket gjorde att mitt grid fick 3 columns även när jag ville ha 2. Jag var tvungen att ändra det med en speciell class som jag gav till just dessa element och med den ändrade till span 2 istället. Jag var också tvungen att byta mina img taggar mot div med classer igen. Då jag tyckte img taggen var funktionen som jag ville ha kunde jag däremot inte ändra bilden på den när jag sen bytte över till desktop. Jag skulle ha en större bild på desktop än på mobile så man slipper ladda ner lika stora bilder när man går in på hemsidan på mobilen. Detta kunde man inte göra med img taggar (men man kan säkert med javascript) och därför använde jag div istället. Det gör dock inte så stor skillnad bara att man specificerar storleken på elementet när man säger vilken bild som ska vara på vilken div.

Vad gick bra?
Bildredigeringen gick snabbt och enkelt.

Vad gick dåligt?
mina img taggar blev till ett problen när jag bytte till desktop så bytte ut dem mot div med class istället.

# 2019-03-28
Vad har jag gjort?
Börjat anpassa för dektop. Anpassade gridd för desktop på alla sidor.

Hade problem med att sätta en margin mellan de tre "seperators" på product sidan då det inte fick plats med margin och allt puttades till höger.

Löste det genom att göra tunna extra columner i gridd istället där inget kan lägga sig. Detta var pga seperators alltid var 100% width och jag ville inte ändra det för jag använder dem på så många ställen .

Vad gick bra?
Inte så mycket

Vad gick dåligt?
Att anpassa gridd på Home sidan så att de sex små fyrkanterna lade sig brevid den stora.

# 2019-03-27
Vad har jag gjort?
ag har gjort bilderna som ska "säljas". Jag har gjort tre olika bilder, deepblue, the gentleman och Lonesome tree. Alla tre gjordes i paint och redigerades i photoshop för att mobil anpassas. Alla bilder har därför en vanlig version och en mobile version där jag scalade ner bilderna för att passa för mobilen. Den vanliga versionen kommer jag ha kvar även om den inte tänker användas till desktop versionen för att undvika destruktiv bildredigering, i fall jag skulle vilja ändra på något. 

Jag kopierade buy.html en till varje bild och bytte namn på buy.html till deepblue.html . Jag hade först alla bilder i en div med en tempbox class. Men då märkte jag att bilderna inte alltid visades helt då alla tempbox element var lika stora. Därför bytte jag till att använda en img tag istället då de har olika storlek beroende på bilden som används. På grund av att alla bilder hade olika dimensioner så var detta mer lämpligt då de kunde ha olika former med en img tagg istället. Jag bytte också min grid på produkt listan samt specefika produkt sidan (products.html och deepblue/gentleman/Lonesome-tree .html) istället för att använda fractions bytte jag till auto på mina rows då jag ville att de skulle anpassas till innehållet och då lät mig lättare ändra på saker som margin på de olika elementen. Märkte också att det var rätt onödigt att ha 2 kolumner på dessa sidor då de gjorde att saker inte centrerade sig rätt. Därför bytte jag mina 2 colums som var 1 fr var till 1 kolumn som var 100%.

Vad gick bra?
Bild redigeringen.

Vad gick dåligt?
inget.

# 2019-03-26

Vad har jag gjort?
Ändrade xd skiss för jag hade glömt en produkt sida, samt ändrade pilar till en read more knapp. Jag tog bort Landscape och portait sidorna och bytte ut dem mot en stor product sida itsället då jag kom på att de skulle vara samma sak ändå.

Dessa ändringar gjorde jag inte bara i min xd prototyp utan också på min hemsida. 
Ändrade i menyn så att det bara finns tre alternativ då landscape och portraits blev till en. Lade till hur det ska se ut när en produkt ligger i produkt listan samt lade till en read more knapp. Det är en a tag som deler till buy.html där man kan se bilden, målarens namn, lite info m bilden, storlek, pris och en köp knapp. 

Vad gick bra?
Det mesta gick bra då jag inte stötte på så många problem. Men jag kom på att jag hade glömt en sida för produkten när man vill köpa dem. Från början hade jag tänkt att ha en knapp som bara puttade ner allt annat i listan och visade info pris och en köp knapp. Men jag kom på att det inte skulle gå om man tryckte på en produkt från deals-sidan som man startade på. Därför ändrade jag det i min skiss vilket gick bra. Jag kom också på att portraits och landscapes var identiska så jag kombinerade dem till en sida för att spara jobb, vilket också gick bra. 

Vad gick dåligt?
inget då jag inte gjorde något allt för komplicerat.

# 2019-03-21

Vad har jag gjort?
ersatte mitt gamla grid i wrapper med ett grid container element. Detta element har allt förutom header i sig då jag ville ha en margin på mitt grid utan att bakgrundsfärgen inte sträckte sig hela vägen ut i kanterna. Jag lade till de element där bilder ska sitta samt gjorde så att texten deals var i rätt storlek och satt på rätt platts. Jag ändrade min position från sticky till fixed på headern då position sticky puttade ner alla andra element när man öppnade menyn (vilket jag inte ville). Jag experimenterade runt med många olika sätt att göra menyn på. Först tänkte jag att menyn skulle vara samma storlek hela tiden bara att man inte visade hela(top: - negativt värde) , men när man trycker på meny knappen visas hela (top: 0). Detta fungerade inte helt som jag ville medans jag hade position sticky så jag testade att istället göra själva menyn större när man trycker på knappen. Detta gjorde att allt puttades ner när man tryckte på knappen vilkte inte var det som jag ville. Till slut kom jag på att man kunde använda position fixed och använde då min första metod fast med position fixed så fick jag funktionen som jag var ute efter(menyn åker över allt content istället för att putta ner allt). Jag lade till länkar till 3 andra sidor samt fixade så de blev rätt storlek och färg, samt att de sätts på rätt platts efter man har tryckt på menyn.

Vad gick bra?
Det gick bra att lösa mina problem även fast jag hade svårt med dem rätt länge. Jag blev lite irriterad men nu när det är löst känner jag mig nöjd. 

Vad gick dåligt?
när jag gjorde mitt nya grid blev det längre än wrapper längden. Så den sträckte sig ner längre än bakgrunden. Detta var pga wrapper hade en height i vh och när jag satte grid container till 100% så sträcker den sig längre än bakgrunden. Detta löste jag genom att ta bort height då den istället skulle anpassas till innehållet vilket fungerar bättre. Jag råkade också använda fel position på min header och var då tvungen att experimentera med massa olika lösningar för att få funktionen jag letade efter(lösningen beskriver jag i vad har jag gjort delen).


# 2019-03-14

Vad har jag gjort?
Jag har lagt till min header, en meny knapp, texen "True art" på headern , ett grid och en vit linje

Vad gick bra?
det gick bra att centrera mina element när jag slutade använda align items och justify content. Tex valde jag att sätta margin på sidorna av saker istället för att lägga dem i mitten.

Vad gick dåligt?
Det var svårt att centrera mina objekt utan att centrera allt. Det gick inte super bra med att centrera det som jag ville med align items och justify content och liknande. Så jag valde att använda position absolute istället. 

# 2019-03-07

Vad har jag gjort?
Idag gjorde jag klart min skiss. Jag hade bara skiss till min mobil sida och gjorde därför desktop sidan. Sedan gjorde jag mapp strukturen till projektet och lade till main.css, index.html, main.js

Vad gick bra?
Det gick bra att göra klart min skiss då jag fick en väldigt bra idé. Min header som var på mobil sidan blir till min sidebar på desktop.

Vad gick dåligt?
inget gick dåligt.