Welcome to the webbutveckling-projekt-3 wiki!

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