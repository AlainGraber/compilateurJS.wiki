## But
Créer un interpréteur d'un langage s'inspirant de la **syntaxe de base** d'[ECMAScript](https://fr.wikipedia.org/wiki/ECMAScript) (JavaScript).

### Fonctionnalités de base
* déclarations et assignations de variables
* opérations (unaires et binaires) sur des expressions
* déclarations et appels de fonctions (avec ou sans arguments)
* boucles ``while``
* instructions ``console.log`` permettant le *print*
* opérateur comparaisons (<> == !=)

Par exemple :
```js
function f(x) {
  return x + 0.1;
}

var i = 0;

while (i < 10) {
  console.log(i, f(i));
  i++;
}
```

### Fonctionnalités optionnelles
* Ajout du support de la boucle ``for``, par exemple :
```js
for(var i = 0; i < 10; i++) {
  console.log(i);
}
```
* Ajout du support des chaînes de caractères et de la concaténation, par exemple :
```js
var string1 = 'foo';
var string2 = 'bar';

var string3 = string1 + string2;
```
* Ajout des types booléens et des structures conditionnelles (``if``/``else``), par exemple :
```js
var isTrue = true;

if(isTrue) {
  console.log('True');
} else {
  console.log('Not true');
}
```
* Ajout du support des tableaux, par exemple :
```js
var foo = [
  1,
  "bar",
];

console.log(foo[0]);
console.log(foo[1]);
```

