# Refactoring Code

Het structureren van je code is erg belangrijk. Niet alleen als je met andere developers werkt, maar ook voor jezelf. Ik heb onderzoek gedaan en ik heb de voorbeelden van (R, 2016) gebruikt.

## 1: Use Explanatory Variables

Goede benamingen die vanzelfsprekend zijn is heel belangrijk. Ik merkte in mijn eigen code dat ik dat niet zo consistent deed. Op sommige plekken gebruikte ik goede namen, maar weer op andere plekken zat ik ook zelf te kijken hoe het daarmee zat.

#### Voorbeeld:

<img src="images/refactor1.png" width="300px">

Zoals boven te zien was naam van de variabele 'people'. Dit is niet exact genoeg en stel we hebben het over meerder personen in de applicatie dan weten we niet precies wat daarmee bedoeld wordt. Omdat ik maar aan 1 feature werk is het voor mij wel vanzelfsprekend waar het over gaat, maar als het een grotere applicatie is en er zijn meerdere stakeholders die daarvan gebruik maken, dan is het erg van belang dat er exacte benamingen zijn.

<img src="images/refactor2.png" width="300px">

Dus heb ik de naam veranderd naar usersApp. Dit is veel concreter en men weet gelijk dat het om gebruikers binnen de app gaat.

## 2: Use Consistent Capitalization

Dit valt onder de categorie formatting. Hiervoor gebruik ik ESLint en Prettier om het consistent te houden.

#### Voorbeeld:

<img src="images/refactor3.png" width="300px">

Ik gebruikte op sommige plekken een hoofdletter en weer op andere kleinletters.

<img src="images/refactor4.png" width="300px">

Dus dat heb ik aangepast!

## 3: Only comment things that have business logic complexity

Comments moeten een toegevoegde waarde hebben. Het is geen vereiste, dus men moet niet zomaar klakkeloos comments bij voegen die geen meerwaarde hebben. Want als het goed is spreekt het document voor zich... Ik heb naar mijn eigen code gekeken en ik moest even slikken :) Doordat ESLint gebruik en daarmee mijn code veel format en lint, had ik waarschijnlijk comments toegevoegd die geen toegevoegde waarde hadden. Een andere developer zou niet snappen wat er daar gebeurt.

#### Voorbeeld:

<img src="images/refactor5.png" width="300px">

Zoals te zien comments die ESLint voor mij heeft toegevoegd om me een fout wijs te maken.

<img src="images/refactor6.png" width="300px">

Dus dat heb ik weggehaald!

## 4: Don't add unneeded context

We weten dat goede benamingen belangrijk zijn, maar wat ook belangrijk is, is om geen onnodige context toe te voegen.

#### Voorbeeld:

<img src="images/refactor7.png" width="300px">

Hier is mijn code onduidelijk doordat de naam teveel onnodige informatie gaf.

<img src="images/refactor8.png" width="300px">

## 5: Avoid positional markers

Dit zorgt voor een onverzorgde en onduidelijke sfeer in je code.

#### Voorbeeld:

<img src="images/refactor9.png" width="300px">

Ik wilde de code voor de server afscheiden van de rest van mijn code. Vandaar dat ik het zo had gedaan, maar dit zorgt alleen maar voor meer onduidelijkheid en inconsistentie.

<img src="images/refactor10.png" width="300px">

Dit heb ik verbeterd.

### Bron:

R. (2016). Ryanmcdermott/clean-code-javascript. Geraadpleegd op 11 mei 2021, van https://github.com/ryanmcdermott/clean-code-javascript
