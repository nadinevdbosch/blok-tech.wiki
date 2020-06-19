## Wat is scope?
Scope is kort gezegd de toegankelijkheid  van variabelen, functies en objecten in een bepaald deel van je code tijdens runtime.
Maar waarom zou je de zichtbaarheid van bijvoorbeeld variabelen beperken? Een groot voordeel is dat scope een soort van beveiliging is van je code. Je hebt alleen toegang tot bepaalde stukken code op de plekken waar je ze ook daadwerkelijk nodig hebt. Ook lost scope het naamgevingsprobleem op wat je soms kan hebben. Je kan functies of variabelen nu dezelfde naam geven zolang het maar in een ander bereik zit.

Voorbeeld met function done

## Local scope
Wanneer een variabel binnen een functie wordt gedefinieerd, kan het alleen binnen die functie worden gebruikt. Dat noemen we Local scope. Wanneer je bijvoorbeeld een variable met de naam “number” aanmaakt binnen “functionOne” (zie onderstaande code) dan heb je alleen toegang tot deze variable binnen “functionOne”. Wanneer je bij “FunctionThree” ```console.log(number)``` probeert uit te voeren, zal je undefined terugkrijgen. Dit komt omdat je binnen deze functie geen toegang hebt tot de variabel binnen een andere functie.

```
// Global Scope
function functionOne() {
    	//Local Scope 1
	var number = 10
    function functionTwo() {
        // Local Scope 2
    }
}

// Global Scope
function FunctionThree {
   	//Local Scope 3
	Console.log(number); // Uncaught ReferenceError: number is not defined
}
// Global Scope
```

## Global scope
Alle variables die niet binnen een functie worden gedefinieerd, maar erbuiten, noemen we de global scope. Wanneer je hier een variabel aanmaakt, kan je die overal gebruiken. Wanneer we bijvoorbeeld een variabele aanmaken met de naam “hello” binnen de global scope en we willen deze ook gebruiken binnen “functionOne”, “functionTwo” én “functionThree”, dan kan dat (zie onderstaande code). 

```
// Global Scope
var hello = ‘hello my friend’
function functionOne() {
    	//Local Scope #1
	Console.log(hello) // logs ‘hello my friend’
    function functionTwo() {
        // Local Scope #2
	  Console.log(hello) // logs ‘hello my friend’
    }
}

// Global Scope
function FunctionThree {
   	//Local Scope #3
	Console.log(hello) // logs ‘hello my friend’
}
// Global Scope
```

## Block statements
Wanneer je bijvoorbeeld if, switch, for en while statements gebruikt terwijl ze niet binnen een functie staan, creëer je geen nieuwe scope. De variabele “name” staat alsnog in de global scope en is overal te gebruiken. (zie onderstaande code)

```
if (true) {
    var name = 'Nadine'; // nog steeds in de global scope
}

console.log(name); // logs 'Nadine'
```

ES6 introduceerde de keywords let en const. Deze keywords kunnen gebruikt worden in plaats van het var keyword. Deze creëeren wél een nieuwe scope (zie onderstaande code). 

```
if (true) {

    // name is in de global scope vanwege het 'var' keyword
    var name = 'Nadine';
    // hobby is in de local scope vanwege het 'let' keyword
    let hobby = 'Sleeping';
    // age is in de local scope vanwege het 'const' keyword
    const age = 20 ;
}

console.log(name); // logs 'Nadine'
console.log(hobby); // Uncaught ReferenceError: likes is not defined
console.log(age); // Uncaught ReferenceError: age is not defined
```

## Bronnen
* Rascia, T. (2020, 30 maart). Understanding Variables, Scope, and Hoisting in JavaScript. Geraadpleegd op 2 juni 2020, van https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript

* Ahmed, H. (2017, 15 februari). Understanding Scope in JavaScript. Geraadpleegd op 1 juni 2020, van https://scotch.io/tutorials/understanding-scope-in-javascript

* Salcescu, C. (2020, 30 april). An introduction to scope in JavaScript. Geraadpleegd op 2 juni 2020, van https://www.freecodecamp.org/news/an-introduction-to-scope-in-javascript-cbd957022652/