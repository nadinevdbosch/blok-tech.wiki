Hoisting is het javascript-meganisme dat ervoor zorgt dat functieverklaringen en variabelen naar boven worden verplaatst voordat de code wordt uitgevoerd.

## Het verschil tussen undefined en ReferenceError
* Wanneer je in javascript bijvoorbeeld console.log(typeof car) wilt uitvoeren zonder dat er een variabele met de naam 'car' is gedefineerd, krijg je 'undefined' terug in de console.
* Wanneer je in javascript bijvoorbeeld console.log(car) wilt uitvoeren en je dus toegang wilt tot de variabele zelf; krijg je ReferenceError: variable is not defined terug in de console.

## Hoisting variabelen
In de onderstaande afbeelding zie je de volgorde waarin variabele worden gedeclareerd en geïnitialiseerd.

AFBEELDING

Je kan in javascript ook een variabele tegelijkertijd declareren als initialiseren. (zie onderstaande code)
var hello = 'Hello my friend'

Zoals ik al heb eerder heb genoemd worden alle variabelen- en functiedeclaraties naar de bovenkant van hun bereik 'gehesen'. De variabele declaraties worden ook al verwerkt voordat een code wordt uitgevoerd om zo errors zoals undefined te voorkomen.

Wanneer je een waarde meegeeft aan e
