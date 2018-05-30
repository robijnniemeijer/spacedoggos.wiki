Welcome to the spacedoggos wiki!

https://www.bitdegree.org/courses/learn-solidity-space-doggos/lesson/1/using-structs

Vandaag heb ik in github een start gemaakt om mijn course te documenteren. ik hoop er beeld en misschien zelfs wel bewegend beeld te kunnen vastleggen om het proces van leren een beetje te documenteren en om mijn hindernissen, oplossingen en elders te stellen vragen in beeld te brengen. Tegelijkertijd wil ik er wat handigheid met github mee aanleren.

* Ik leg alle commando;s hier vast en beschrijf ze in het NL om de informatie nog eens in eigen woorden samen te vatten.
* Ik documenteer met printscreens of geknipte items: ik sla ze op in een aparte map op mijn laptop tot ik morgen kan vragen hoe dat in github zou kunnen.
bestand staat hier: afbeeldingen - map - 1. spacedoggos
* Ik noteer apart nog eens alle commando's op een "spiekbriefje" wat ik ergens thuis ophang



Bij het aanleggen van deze github liep ik vast op het eerste scherm: wil ik dit wel in mijn laptop opslaan? Niet voor gekozen om te kijken of het ook volledig elders kan. 
Zo ben ik op dit scherm gekomen: zie printscreen

# 1: hoe werk je hier met plaatjes
# 2: hoe vind je de bewaarde pagina terug
# 3: kun je een aparte plek maken voor al je vragen
# 4: hoe werkt die resultregel uit chapter 4: in het voorbeeld staat een vergelijking die nergens op slaat als je eerst zegt uint result = 0
# 5: is in chapter 7 dit wel logisch? als a al een waarde heeft zou je hem niet als uint a maar als a opnemen, idem voor b of is het idee hier nu juist dat je nog geen waarde weet, maar wel wat je met de waardes wilt doen (dit lijkt mij het antwoord?!)
#6: in chapter 8 heb ik moeite de vraag te lezen: is hij in begrijpelijk nederlands over te zetten en kan ik hem dan wel maken?
#7 chapter 8 - waarom een accolade om in de functie iets toe te voegen?
#8 chapter 8 - het lijkt alsof de antwoorden een andere syntax (opbouw) hebben dan de les
#9 chapter 9 - waarom mag je mapping zonder het woord mapping en de manier met het pijltje toepassen, dus niet zoals eerder mapping(address => Doggo) doggos;


**Chapter 1**

In de eerste les leer je over het definieren van het contract, het moet een naam hebben
voorbeeld: 
contract pizza {

 } 
tussen de accolades staat het contract

**Chapter 2**

en het definieren van de solidity versie: 
bij updates kan je contract niet veranderd raken doordat er een nieuwe versie is
voorbeeld:
pragma solidity ^0.4.20;

**Chapter 3**

en tenslotte hoe het werkt met variabelen:
je leert deze:
boolean - bool : true of false
unsigned integer - uint : 256 bits (bepaalt max grootte van het getal, kan alleen positieve getallen omvatten
integer - int : 256 bits 

uint 8 uint 16 uint 24 etc: minder bits, altijd in stappen van 8 van 8 t/m 256
int 8 int 16 zelfde principe

address - address - voor het vastleggen van een ethereum adress

string : voor het vastleggen van tekstinformatie of variabelen die tekstinformatie bevatten

code van deze les:
pragma solidity ^0.4.20;

contract SpaceDoggos {

    uint maxPlanetsPerSystem = 10;
    uint minPlanetsPerSystem = 3;

    uint planetCodeDigits = 7;
    uint systemCodeDigits = 7;

    // Write your solution below

**Chapter 4**

volgende thema (chapter 4) gaat over rekenkundige bewerkingen:
 Arithmetic operations
Integers can be used for arithmetic operations:
Addition x + y
Subtraction x - y
Multiplication x * y
Division x / y
Remainder x % y
Exponentiation x ** y (x to the power of y)

uint x = 16;
uint spacePizza = 4;
uint result = 0;


result = x + spacePizza;     // 16 + 4 = 20
result = x - spacePizza;     // 16 - 4 = 12
result = x * spacePizza;     // 16 * 4 = 64
result = x / spacePizza;     // 16 / 4 = 4
result = x % spacePizza;     // 16 % 4 = 0
result = x ** spacePizza;    // 16 ^ 4 = 65536

voorbeeld: 

uint pizzaSlices = 6;
uint people = 2;
uint slicesPerPerson = pizzaSlices / people;

voorbeeld van de oefening:

Task
Create two new uint variables called planetCodeModulus, systemCodeModulus
For planetCodeModulus, exponentiate 10 by planetCodeDigits
For systemCodeModulus, exponentiate 10 by systemCodeDigits


wat je hier met name leert is dat een eerder gedefinieerde waarde niet weer met uint of int ervoor opgenomen wordt
pragma solidity ^0.4.20;

de juiste oplossing (zie onderin):

contract SpaceDoggos {

    uint maxPlanetsPerSystem = 10;
    uint minPlanetsPerSystem = 3;

    uint planetCodeDigits = 7;
    uint systemCodeDigits = 7;

-----chapter 4:

    uint planetCodeModulus = 10 ** planetCodeDigits;
    uint systemCodeModulus = 10 ** systemCodeDigits;

    // Write your solution below

}

**Chapter 5**
structs gebruik je om om een groep variabelen te definieren. Het voorbeeld uit de les is dit:
struct Car {
    string make;
    string model;
    uint16 year;
    uint16 horsepower;
}

ook hier weer: nieuwe variabelen uint, andere gewoon benoemen

opbouw:
struct __naam {
__spec1;
__spec2;
}

het is handig de opdracht te kopieren en er daarna uit te halen wat je niet gebruikt, dit scheelt werk en fouten
hier werken met ctrl c ctrl v

De juiste code na deze opdracht:
pragma solidity ^0.4.20;

contract SpaceDoggos {

    uint maxPlanetsPerSystem = 10;
    uint minPlanetsPerSystem = 3;

    uint planetCodeDigits = 7;
    uint systemCodeDigits = 7;

    uint planetCodeModulus = 10 ** planetCodeDigits;
    uint systemCodeModulus = 10 ** systemCodeDigits;

    struct Doggo {
        string name;
        uint8 breed;
        uint8 color;
        uint8 face;
        uint8 costume;
        uint coordX;
        uint coordY;
    }

    // Write your solution below

}

**Chapter 6**

Mapping helpt je je variabelen daadwerkelijk in te vullen
Nu we weten welke eigenschappen (struct) een doggo kan hebben gaan we de voorbereidingen treffen om daadwerkelijk een doggo vast te leggen, met zijn eigen unieke adres.

hierbij valt op: 
dat er geen spatie na mapping komt!
dat er een key-type, key-value en mappingname zijn
key-type kan geen struct of mapping zijn, wel string, address, bolean, uint of int

mapping(adress => Doggo) doggos; betekent dat deze mapping de naam krijgt doggos en hij op een bepaald ethereum adres het het eerder bewaarde struct Doggo (met de eigenschappen van cf struct met de naam Doggo) vastlegt.

het contract is met de juiste oplossing nu:
pragma solidity ^0.4.20;

contract SpaceDoggos {

    uint maxPlanetsPerSystem = 10;
    uint minPlanetsPerSystem = 3;

    uint planetCodeDigits = 7;
    uint systemCodeDigits = 7;

    uint planetCodeModulus = 10 ** planetCodeDigits;
    uint systemCodeModulus = 10 ** systemCodeDigits;

    struct Doggo {
    string name;
    uint8 breed;
    uint8 color;
    uint8 face;
    uint8 costume;
    uint coordX;
    uint coordY;
    }

    mapping(address => Doggo) doggos;

    // Write your function below



}

**Chapter 7**
Functions: machientjes die een functie voor je uitvoeren (denk aan excel veldje dat een formule bevat maar een uitkomst toont?) "stukjes code die een specifieke taak uitvoeren" is de vertaalde omschrijving in de cursus

je kunt inputs gebruiken, altijd scheiden met een komma!
het is niet nodig, je kunt ook nog onbekende (zie vraag 5) variabelen samen laten verwerken tot een state-value: bijv. var 1 + var 2 = som van beide:

uint sum;
function add(uint a, uint b) {
    sum = a + b;
}

Functions are pieces of code that perform a specific task. Functions can take any number of variables as an input, and it can return a specific value back. In case of Solidity, you can even return multiple values from one function.
Here is a simple function that does not return any data but simply adds two values together and assigns the result to a state variable sum:
uint sum;
function add(uint a, uint b) {
    sum = a + b;
}

Als je data wilt teruggeven zonder de "contract's state" te veranderen pak je het iets anders aan:

function add(uint a, uint b) returns(uint)  {
    return a + b;
}
Het nieuwe keywoord "returns" specificeert de functie output. Twee uints optellen levert een uint. Om een waarde terug te krijgen heb je return nodig voor de wiskundige formule die bepaalt wat je wilt terugkrijgen. 

voor het invoeren van de naam van variabelen gebruik je een _ (dit is niet noodzakelijk in solidity, het is een gebruik)

Bij het beantwoorden maakte ik het mezelf veel te moeilijk:


    // Write your function below
function createDoggo(string _name, uint8 _breed, uint8 _color, uint8 _face, uint8 _costume) {

    }
}

mijn verkeerde antwoord was:


uint createDoggo;
function (string name, uint8 breed, uint8 color, uint8 face, uint8 costume) returns(uint) {return _name,_breed,_color,_face,-costume;
}

code aan het eind van de eerste sessie t/m chapter 7
pragma solidity ^0.4.20;

contract SpaceDoggos {

    uint maxPlanetsPerSystem = 10;
    uint minPlanetsPerSystem = 3;

    uint planetCodeDigits = 7;
    uint systemCodeDigits = 7;

    uint planetCodeModulus = 10 ** planetCodeDigits;
    uint systemCodeModulus = 10 ** systemCodeDigits;

    struct Doggo {
        string name;
        uint8 breed;
        uint8 color;
        uint8 face;
        uint8 costume;
        uint coordX;
        uint coordY;
    }

    mapping(address => Doggo) doggos;

    function createDoggo(string _name, uint8 _breed, uint8 _color, uint8 _face, uint8 _costume) {
        // Create your struct below



    }
}

# Chapter 8
Structs creeren: Na het raamwerk te hebben gedefinieerd kun je waarden toewijzen: vaste en variabele.
Handig voorbeeld:
Creating structs
Structs are created by specifying the values for each struct property.

struct Car {
    string make;
    string model;
    uint16 year;
}

function makeCar(uint16 _year) {
    Car myCar = Car({
        make: "Nissan",
        model: "Micra",
        year: _year
    });
}

moeilijk is hier de eerste zin - wat is de bedoeling ervan?
let op: struct begint en eindigt met accolade!
function zet om de nu met waarden ingevulde struct nog weer haakjes en eindigt met ;

DIT EVEN NAVRAGEN ? NAZOEKEN
function begint met naam van de functie (kan met een variabele erin zoals _year hierboven) 
gevolgd door een inleiding die beschrijft dat de function voor Car myCar in het struct Car de volgende waarden geeft aan de variabelen, nl. make: "Nissan", model: "Micra", year: _year 

Storage Types
Solidity heeft twee opslagopties: storage (op de blockchain) of memory goedkoper, maar niet voor eeuwig - een tijdelijke plek die verdwijnt als de info  niet meer nodig is. By default, refereren structs en arrays naar storage, alle andere variabelen gebruiken memory. Als je zeker wilt zijn dat een bepaalde variabele als memory worden opgeslagen (bijv. vanwege kosten dus) gebruik je het memory keyword:

Pizza memory favoritePizza = Pizza({type: "pepperoni"});

