## Opdracht
Doe een WCAG test op een bestaande website en rapporteer daarover.

Ik heb gekozen om [de site van mijn oude voetbalclub](https://www.fcaalsmeer.nl/) te testen. 


![Screenshot 2023-10-18 at 10-58-52 FC Aalsmeer](https://github.com/lisagjh/all-human-wcag-audit/assets/131701505/0c035297-ff5e-45bd-b528-d7d8e8ca9643)





## Lighthouse Test

Zoals op deze afbeelding te zien is, is de score niet best. 

<img width="750" alt="Scherm­afbeelding 2023-10-18 om 11 00 30" src="https://github.com/lisagjh/all-human-wcag-audit/assets/131701505/60859141-9159-4e0b-86bd-75748dfd430f">

Er waren een aantal problemen bij deze site. Voornamelijk met de semantiek.

### Problemen
Names & labels:
* Buttons do not have an accessible name

Oplossing: tussen tekst die te onderscheiden is voor screen reader gebruikers, `aria-label` attribuut gebruiken of `aria-labelledby` naar element met tekst die wel te onderscheiden is met een screen reader.

* Image elements do not have [alt] attributes

Oplossing: bij elk `img` element een `alt` attribuut met een beschrijving toevoegen.

* <frame> or <iframe> elements do not have a title

Oplossing: voeg een `title` attribuut toe aan `iframe` elementen.

* Links do not have a discernible name

Oplossing: geef de links zichtbare namen, gebruik geen device-specific JavaScript events maar device-independent events.

Contrast:
* Background and foreground colors do not have a sufficient contrast ratio.

Oplossing: veel van deze "failing elements" waren kleine grijze tekst op een witte achtergrond, wat niet echt belangrijke informatie is. Andere waren de groene knoppen met witte tekst. Er zijn sites/browser extensies/devtools? waar je het kleurcontrast kan checken en aan de hand daarvan het contrast kan vergroten. 

Navigation:
* Heading elements are not in sequentially-descending order

Oplossing: headings op de juiste volgorde gebruiken, niet zo van een h2 naar een h4 gaan.


### Passed audits
* [aria-*] attributes match their roles
* [aria-hidden="true"] is not present on the document <body>
* [aria-*] attributes have valid values
* [aria-*] attributes are valid and not misspelled
* [user-scalable="no"] is not used in the <meta name="viewport"> element and the [maximum-scale] attribute is not less than 5.
* [aria-hidden="true"] elements do not contain focusable descendents
* Document has a <title> element
* [id] attributes on active, focusable elements are unique
* <html> element has a [lang] attribute
* <html> element has a valid value for its [lang] attribute
* Form elements have associated labels
* Links are distinguishable without relying on color.
* Lists contain only `<li>` elements and script supporting elements (`<script>` and `<template>`).
* List items (`<li>`) are contained within `<ul>`, `<ol>` or `<menu>` parent elements
* Tables use `<caption>` instead of cells with the `[colspan`] attribute to indicate a caption.
* Cells in a `<table>` element that use the `[headers]` attribute refer to table cells within the same table.
* Values assigned to role="" are valid ARIA roles.
* Image elements do not have `[alt]` attributes that are redundant text.
* Tables have different content in the summary attribute and <caption>.


## Handmatige test
Voor de handmatige test heb ik eerst het artikel [How To Do an Accessibility Review](https://web.dev/articles/how-to-review) doorgelezen.
Ik ben begonnen met door de site te tabben. Dit werkt niet. De zoekbalk pakt ie wel, maar er is geen focus state op, dus je moet echt zien dat de zoekbalk een stukje groter word en dat je kan typen. 
Er staan een aantal images op de website, zo staat er in de header een logo en een foto van een volle tribune. Hier staan geen alt attributen bij. Ook staan er logo's van de sponsoren, die geen alt attribuut hebben. De gebruikelijke regel hier, volgens het artikel, is dat er geen alt nodig is als de img alleen voor presentatie doeleinden is, en geen essentiële informatie. 
