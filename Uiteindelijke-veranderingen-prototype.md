Na de laatste test sessie wilde ik nog een eind sprint maken waar ik de perfecte applicatie neerzet voor Eric. Hierbij wilde ik rekening houden met de informatie die ik had gekregen vanuit de laatste test sessie. Eric heeft tijdens dit gesprek verschillende functionaliteiten laten horen en deze heb ik zo goed als allemaal toegevoegd in mijn uiteindelijke ontwerp.

### Volgorde van emoties

Eric gaf aan tijdens de laatste test sessie dat ik kon kijken naar welke emoties er vaker worden gebruikt in het dagelijks leven van de mens. Ik heb hiervoor wat onderzoek gedaan en gekeken wat de belangrijkste emoties waren, deze heb ik vooraan gezet in de `emotie` knoppen lijst.

> Happy -> Angry -> Anxious -> Sad -> Confused -> Excitement -> Disgust

[Emoties](https://www.psychologenpraktijk-fidelis.nl/kennisbank/emoties)

### Neutrale berichten kunnen versturen met de `Enter` knop

Eric wilde in eerste instantie een bericht kunnen versturen door middel van de `emotie` knoppen, maar wilde ook nog wel via de `enter` knop een `neutraal` bericht kunnen versturen. Dit heb ik toegevoegd in mijn uiteindelijke ontwerp en Eric kan nu wanneer hij op enter klikt een bericht sturen met een `neutrale` emotie.

<img width="739" alt="Schermafbeelding 2021-04-26 om 15 56 45" src="https://user-images.githubusercontent.com/40355914/116094694-0bf11e80-a6a8-11eb-8440-dd958b11d5a9.png">

### Extra informatie over de `emotie` knoppen

Eric vond de knoppen nog best moeilijk te begrijpen, omdat er geen extra uitleg bij was gegeven. Ik heb nu extra functionaliteiten toegevoegd dat er een `tooltip` komt wanneer je over de knop hovert. In deze `tooltip` krijgt Eric te zien hoe het `emotie` bericht eruit ziet, waarin hij de animatie, lettertype en `emotie` status ziet als preview.

<img width="272" alt="Schermafbeelding 2021-04-26 om 16 01 16" src="https://user-images.githubusercontent.com/40355914/116095396-a81b2580-a6a8-11eb-985f-e84f8a46c6a7.png">

Ook wilde ik een emoticon linken met de `emotie` knop dus ik heb bij elke knop een emotie toegevoegd die hierbij hoort.

<img width="1281" alt="Schermafbeelding 2021-04-26 om 16 02 08" src="https://user-images.githubusercontent.com/40355914/116095549-cf71f280-a6a8-11eb-82cd-bf893569e87f.png">

### Het daadwerkelijk kunnen chatten met een ander persoon

Tijdens een test demo van mijn medestudent vertelde Eric dat hij graag tegen iemand wil chatten en niet tegen zichzelf. Dit heb ik toegevoegd door middel van `socketIO` en nu kan Eric daadwerkelijk met zijn vrienden chatten in deze chat room in plaats van dat hij alleen maar tegen zichzelf zit te praten.

<img width="1552" alt="Schermafbeelding 2021-04-26 om 16 10 31" src="https://user-images.githubusercontent.com/40355914/116096912-f4b33080-a6a9-11eb-8469-2a131d929fbe.png">

### Comic chat / normal chat switch functionaliteit

In mijn laatste test sessie had ik een demo gemaakt die gebaseerd was op `comic speech bubbles`, om op deze manier je emotie over te brengen in een bericht. Eric vond dit idee erg leuk alleen vond hij het lastig voor een mobiel device, omdat het zulke grote `speech bubbles` waren. Ik heb de feature nu zo toegevoegd dat je het allebei kan gebruiken. Er is een optie om dus `comic speech bubbles` te sturen, maar Eric kan ook gewoon normale berichten blijven sturen. Het is me niet gelukt om dit te maken voor de mobiele versie, omdat ik hier te weinig tijd voor had.

<img width="1552" alt="Schermafbeelding 2021-04-26 om 16 16 56" src="https://user-images.githubusercontent.com/40355914/116097878-dd287780-a6aa-11eb-93e3-0898b4e4b435.png">

### Speech to text functionaliteit toevoegen

In de laatste test sessie had ik een vraag gesteld aan Eric hoe hij het zou vinden om een bericht te kunnen inspreken en dan deze te plakken in het bericht veld. Dit vond hij een gaaf idee en heb ik dus in werking gezet. Het is nu mogelijk om op de `spreek` knop te klikken om dan een bericht in te spreken en door op de `paste` knop te drukken wordt dit bericht in het berichten veld geplaatst. Op deze manier kan Eric zijn hand op de muis houden en hoeft hij niet de hele tijd van muis naar toetsenbord te switchen.

Zelf vind ik dit een van de vetste features die ik heb toegevoegd en ook daadwerkelijk werkt. Het is een feature die Eric zijn interactie met mijn applicatie daadwerkelijk makkelijker maakt, doordat hij zijn hand niet van de muis hoeft af te halen.

<img width="1423" alt="Schermafbeelding 2021-04-26 om 16 20 36" src="https://user-images.githubusercontent.com/40355914/116098693-8f603f00-a6ab-11eb-9e74-82c6ae9f3d39.png">

Na dat ik wat heb ingesproken:

<img width="1420" alt="Schermafbeelding 2021-04-26 om 16 20 52" src="https://user-images.githubusercontent.com/40355914/116098763-9be49780-a6ab-11eb-8c5a-767d9686a919.png">

