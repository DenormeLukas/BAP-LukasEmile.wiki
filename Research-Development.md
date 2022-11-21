_Hieronder vindt u research over de mogelijke technologie keuzes voor dit project._

# Research

## Kinect + Electron

### _Electron_

https://www.electronjs.org/ 

Ik heb gekozen voor Electron. Dit ken ik vanuit onze projectweek waar we Electron gebruikten om ons project mee te maken. Dit lijkt mij een goeie optie om onze game op te maken. Het zorgt ervoor dat het project op cross-platforms kan worden gerunt. Het maakt het mogelijk om desktop apps te maken en maakt gebruik van HTML, CSS en JavaScript. Wat het dus ook toegankelijk maakt met mijn kennis.

### _Kinect 2, NodeJS library._

https://github.com/wouterverweirder/kinect2 

Na het researchen van de Kinect 2, de SDK en alle mogelijkheden. Stuitte ik op een library gemaakt door de enige echte Wouter Verweirder. Deze library maakt het mogelijk om de Kinect 2 te gebruiken in Node.js en Electron apps. Perfect dus voor dit project. 

### _Strapi_

https://strapi.io

Strapi is een open-source headless CMS. Een headless CMS is een Backend Content Management System (CMS) die het mogelijk maakt om content te verkrijgen, posten en aanpassen via de RESTful API. Het is 100% Javascript en dus een goede keuze voor dit project.

We hebben een backend nodig om scores bij te houden. De scores worden dan getoond en motiveert kinderen om elkaars highscore te verbreken. Eventueel zelf de beste van de dag te worden!
***


## Unity

Na de les Unity begon ik me af te vragen of het mogelijk zou zijn ons BAP met Unity te maken. Het lijkt een logischere keuze om een game mee te maken.

De Kinect werkt enkel op Windows Unity. Ik zal dus een andere oplossing voor body tracking moeten zoeken.

### _Unity MARS_

Mixed and Augmented Reality Studio (MARS) is een Unity-extensie die nieuwe functionaliteit toevoegt ter ondersteuning van het maken van augmented en mixed reality-content.

MARS is een Unity-extensie en een reeks bijbehorende apps die de mogelijkheid bieden om objecten en gebeurtenissen uit de echte wereld aan te pakken als GameObjects. Het wordt geleverd met een nieuwe gebruikersinterface en bedieningselementen voor deze dynamische inhoud. MARS bevat een geheel nieuwe simulatiemodus waarmee u uw inhoud kunt testen in verschillende mockups uit de echte wereld met een ongelooflijk korte iteratietijd, en waarmee u inhoud kunt schrijven in de context van een echte omgeving.

_Dit is betalend._

### _ZED Camera_

https://www.stereolabs.com/docs/get-started-with-zed/

Ik besloot dus om toch met Unity te gaan werken omwille van de vele voordelen op vlak van game-development. Ik moest echter nog het body-track 'probleem' zien op te lossen.


## Unity Body Track Research

### Barracuda

Na consult met onze coach bleek dat het lenen van een Kinect en Windows PC een mogelijkheid was. Ook eventuele kosten, als die voor Unity Mars, zijn mogelijk. Dit gaf mij dus terug ruimte om deze methodes verder te onderzoeken.

Ik vond als eerste een [project](https://github.com/digital-standard/ThreeDPoseUnityBarracuda) met Barracuda, die 3D poses kan tracken en een character die laat na doen. Dit is echter een ouder project. Ik had enkele bugs in mijn nieuwere Unity-versie. Met behulp mensen die gelijkaardige problemen hadden kon ik deze bugs oplossen en kreeg ik het project werkende. Het lukte om met de webcambeelden een character in-game te besturen. Het grote nadeel is dat deze methode niet performant is en dus geen ideale optie voor dit project.

### Unity MARS

Zoals eerder vermeld is Unity MARS betalend. Ik startte echter de 45-day trial om wat experimenten uit te voeren. Ik las me eerst wat in op de mogelijkheden. 

Het werd al snel duidelijk dat ik voor de live body tracking, gebruik zou moeten maken van ARkit, een augmented reality tool van Apple. Je kon op die manier dus filters voor snapchat etc maken. De body/face tracking van Unity Mars is dus voornamelijk gericht op het manipuleren van camera input van een Iphone. 

Ik vond dus ook geen enkel voorbeeld waarin Unity Mars werd gebruikt voor een game.

Voor het maken van een game met body tracking is Unity Mars geen juiste keuze.

### Kinect

_Kinect v2 of Kinect Azure?_

De oude Kinect v2 was ontworpen als een XBOX-camera voor body-tracking-ervaringen en was bedoeld om op één plek te worden gestationeerd. Het had een massa van 960 gram met afmetingen van 249 x 66 x 67 mm. Naast het omvangrijke uiterlijk werden er twee kabels meegeleverd die op een Windows-pc moesten worden aangesloten. Integendeel, de nieuwe Azure Kinect is half zo groot en zwaar. Het wordt geleverd met een gladde USB-C-type kabel. Bij het gebruik van Azure Kinect we ons echter al snel dat dat meestal niet genoeg is en dat de kabel moet worden verlengd.

Het lijkt erop dat Microsoft is overgestapt van Kinect, bekend als een gaming-randapparaat, naar een stand-alone 3D-camera, waardoor de deur wijd openstaat voor de nieuwe technologie van volumetrische opname.

Aangezien wij op een game focussen lijkt de **Kinect v2 mij een betere keuze.** Deze is veel betaalbaarder en meer dan genoeg voor onze doeleinden.

### Vitruvius

Eenmaal de keuze van Kinect en Unity gemaakt was, diende ik een manier te zoeken om deze te linken. Na lang onderzoek en weinig resultaat kwam ik uit op [Vitruvius](https://vitruviuskinect.com/). 
Vitruvius is een 3D motion framework. Het biedt veel mogelijkheden, wij zullen dit voornamelijk voor 1 functie gebruiken, Avateering. 
Avateering is het principe waarbij een 3D-model de bewegingen kan nabootsen en volgen van een persoon die voor een Kinect-sensor staat. Dit wordt door Vitruvius vrij simpel gemaakt en zullen we dus ook gebruiken.



# Slot en kosten schatting.

We beslissen dus om te werken met de Kinect v2, Unity en het Vitruvius framework.

## Software

De software Unity kan gratis worden gebruikt met mijn personal license. Zolang dit project niet commercieel geruikt wordt is dit geen probleem.
Vitruvius (Academic License), kost 30 dollar excl. BTW. 

## Hardware

De kinect v2 sensor kost 60 - 100 euro, afhankelijk van de aanbieder. Deze is cruciaal voor dit project en dus een must.
Er zal ook een windows pc nodig zijn. Deze moet windows zijn, omdat deze anders niet met de Kinect compatibel is.
De pc moet minimum volgende specs hebben.

* 64-bit (x64) processor
* Physical dual-core 3.1 GHz (2 logical cores per physical system) or faster processor
* USB 3.0 controller dedicated to the Kinect for Windows v2 sensor or the Kinect Adapter for Windows for use with the Kinect for Xbox One sensor
* 4 GB of RAM
* Graphics card that supports DirectX 11
* Windows 8 or 8.1, Windows Embedded 8, or Windows 10

Tenslotte zou de game worden getoond op een groot scherm of projectie. Dit kan door JEFF geleend worden, deze prijs kunnen zij beter inschatten dan wij dat kunnen.

**_De inschatbare kosten komen (voorlopig) dus op maximum 130 euro._**











