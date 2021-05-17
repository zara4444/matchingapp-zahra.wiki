# Frontend week 3 - Research Scope & Context

## Scope

Scope is de toegankelijkheid van variabelen, functions en objects. Een scope bepaalt de toegankelijkheid en zichtbaarheid van deze variabelen in verschillende gebieden van je code.
Scope is belangrijk om toe te passen omdat het veiligheid aan je code biedt. Hiermee maken we het mogelijk dat gebruikers geen toegang tot alles hebben. Daarnaast kan het je ook helpen om efficiënter te werken, bugs te tracken en dat te voorkomen/verhelpen.

### Twee soorten scopes:

In Javascript hebben we twee soorten scopes: global scope en local scope.
Variabelen die binnen een function zitten bevinden zich in een local scope. En variabelen die buiten een function zitten, bevinden zich in een global scope.

Wanneer je JS schrijft, bevind je je al in een global scope. Er bestaat maar één global scope in een JS-document. Variabelen binnen een global scope kunnen geopend en gewijzigd worden in elk andere scope.

Variabelen die binnen een function gedefinieerd zijn, zitten in een local scope. En ze hebben een verschillende scope voor elke aanroeping van dat function. Je kunt ook nesten en meerdere local scopes in een local scope hebben.

**Voorbeeld:**

```
// Global scope
function rodeAuto() {
    // Dit is de eerste local scope
    function blauweAuto(){
        // Dit is de tweede local scope
    }
}

// Global scope
function meerkleurigeAuto() {
    // Dit is de derde local scope
}
// Global scope
```

<img src="images/scope.png" width="300px">

## Context

Terwijl Scope refereert naar de zichtbaarheid van variabelen, refereert context naar een object. In een object refereert de keyword ‘this’ naar een specifiek object en biedt een interface naar de eigenschappen en methoden die lid zijn van dat object. Wanneer een functie wordt uitgevoerd, verwijst de keyword ‘this’ naar het object waarin de functie wordt uitgevoerd.

**Voorbeeld:**

```
merk = 'apple';

var krijgen = {
    merk = 'samsung',
    krijgMerk: function(){
        return merk;
    }
};

console.log(krijgen.krijgMerk() ); // apple
```

Wat er hierboven gebeurt is dat we gewoon **apple** terug te zien krijgen. We maken eerst een global variable aan genaamd merk. Vervolgens maken we _krijgen_ aan. In de object _krijgen_ is _merk_ een property van _krijgen_, en geen variabele. Wanneer er in functions een reference gemaakt wordt naar een variabele, zoekt de Javascript engine de scope chain en geeft de eerste match weer.

### Bronnen:

Ahmed, H. (2019, 8 juli). Understanding Scope in JavaScript. Geraadpleegd op 3 mei 2021, van https://scotch.io/tutorials/understanding-scope-in-javascript

Understanding Context in JavaScript - Object Literals. (2021, 10 februari). Geraadpleegd op 3 mei 2021, van https://blog.kevinchisholm.com/javascript/context-object-literals/

Jimenez, S. (2018). JavaScript: Scope [Illustratie]. Geraadpleegd van https://www.stevethedev.com/blog/programming/javascript-scope-primer
