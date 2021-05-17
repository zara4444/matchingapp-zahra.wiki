# Frontend week 4 - Research Hoisting & Closures

## Hoisting

Hoisting is een concept in Javascript. In andere scripting of server side programmeertalen moeten variabelen en functies declared worden voordat ze gebruikt worden. Echter kunnen variabelen en functies in Javascript gebruikt worden voordat je ze ‘declared’. De Javascript compiler beweegt alle declaraties van variabelen en functies naar de top zodat er geen error plaatsvindt. Dit noemen we hoisting.

**Voorbeeld:**

```
X = 4;

Alert(‘x = ’ + x); // 4 wordt getoond

Var x;
```

De volgende afbeelding toont wat er gebeurt en hoe ‘var x’ naar boven verplaatst wordt:

<img src="images/hoisting.png" width="300px">

Hoisting is alleen mogelijk met declaraties, maar niet met de initialisatie. Javascript verplaatst geen variabelen die op een regel zijn gedeclareerd en geinitialiseerd.

**Voorbeeld:**

```
Alert(‘x = ‘ + x); // display undefined

Var x = 1;
```

## Closures

Closures zijn functions die referen naar onafhankelijke (vrije) variabelen. Oftewel, de function die in de closure gedefinieerd is, herinnert het environment waar het in is gemaakt. Vrije variabelen zijn variabelen die niet lokaal worden gedeclareerd en ook niet als parameter worden doorgegeven.

**Voorbeeld:**

```
function ageGenerator() {
  // Local “free” variable that ends up within the closure
  var num = 1;
  function checkNumber() {
    console.log(num);
  }
  num++;
  return checkNumber;
}

var number = ageGenerator();
number(); // 2
```

Wat er hierboven gebeurt is het volgende: de function ageGenerator maakt een lokale ‘vrije’ variabele num (een nummer) en checkNumber (deze function print num op de console).
De function checkNumber heeft geen lokale variabelen, maar het heeft wel toegang tot de variabelen binnen een andere function, ageGenerator, en dat kan dankzij closure.

<img src="images/closure.png" width="300px">

### Bronnen:

- JavaScript Hoisting. (z.d.). [Illustratie]. Geraadpleegd van https://www.tutorialsteacher.com/javascript/javascript-hoisting
- Hoisting. (z.d.). Geraadpleegd op 14 mei 2021, van https://www.tutorialsteacher.com/javascript/javascript-hoisting
- Kasireddy, P. (2020, 22 mei). Learn JavaScript Closures with Code Examples. Geraadpleegd op 14 mei 2021, van https://www.freecodecamp.org/news/lets-learn-javascript-closures-66feb44f6a44/
