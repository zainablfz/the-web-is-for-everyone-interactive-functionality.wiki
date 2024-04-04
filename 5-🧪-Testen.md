# Can I use 

Met deze opdracht ga ik kijken of de code die ik gebruik wellicht toegankelijk is voor alle browsers. 

* @font-face
* include
* var()
* justify-content: space-evenly
* svg element: cursor

***


## `@font-face`

<img width="679" alt="Scherm­afbeelding 2024-03-27 om 09 41 16" src="https://github.com/zainablfz/the-web-is-for-everyone-interactive-functionality/assets/144009548/714e7e7e-391c-4f23-969a-220c8fa03ddc">

`@font-face` werkt op veel pagina's, maar zorg dat je het goed uittypt, want anders valt de toegankelijkheid erg weg. Typ dan geen `@font-face` in.

<img width="680" alt="Scherm­afbeelding 2024-03-27 om 09 41 35" src="https://github.com/zainablfz/the-web-is-for-everyone-interactive-functionality/assets/144009548/a3842553-c55c-4789-b8f5-ec3483657371">


## `include`

<img width="679" alt="Scherm­afbeelding 2024-03-27 om 09 41 55" src="https://github.com/zainablfz/the-web-is-for-everyone-interactive-functionality/assets/144009548/54406eb3-0f4d-4d1c-ab9f-451fd0b5ba81">


Ik had gekeken naar het `include` element, of die goed wordt gebruikt. Het viel mij op dat bij oudere versies dit element niet werkt. Wat er dus voor kan zorgen dat andere content als `partials` niet meekomen bij het laden van de pagina. Ook als de `server.js` zou uitvallen, zou deze content misschien helemaal niet meekomen.


## `var()`

<img width="683" alt="Scherm­afbeelding 2024-03-27 om 09 42 14" src="https://github.com/zainablfz/the-web-is-for-everyone-interactive-functionality/assets/144009548/fe7efca4-69ca-416a-94d5-fbd7b511eaea">

Het `var()` attribuut kan wel gebruikt worden, het wordt alleen op oudere versies niet ondersteund. Het kan er dus voor zorgen dat je custom properties helemaal niet goed geladen worden wanneer je gebruik maakt van een oudere browser. 

## `justify-content: space-evenly`

<img width="682" alt="Scherm­afbeelding 2024-03-27 om 09 42 29" src="https://github.com/zainablfz/the-web-is-for-everyone-interactive-functionality/assets/144009548/d69b377b-185a-4f86-b8eb-cab3dfb64415">

Bij veel browsers wordt die bij nieuwere versies al ondersteund, maar bij Internet Explorer het helemaal niet ondersteund wordt. 


## `svg element: cursor`

<img width="679" alt="Scherm­afbeelding 2024-03-27 om 09 42 44" src="https://github.com/zainablfz/the-web-is-for-everyone-interactive-functionality/assets/144009548/e062ded6-71eb-44fd-885e-c6cb841ef840">

Dit wordt totaal niet ondersteund, maar wat houd het element eigenlijk precies in? Op [MDM](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/cursor) staat dat er een custom uiting wordt gemaakt voor een cursor voor een bepaalde actie, dit wordt alleen op geen enkele browser ondersteunt. Ik denk dat het vooral voor andere doeleinde wordt gebruikt als programma's en/of apps.



## `input type: date/time`

<img width="679" alt="Scherm­afbeelding 2024-03-27 om 09 42 58" src="https://github.com/zainablfz/the-web-is-for-everyone-interactive-functionality/assets/144009548/e8131be2-b8ee-4e6d-9720-9566a4a4bdd3">


Veel modernere browsers hebben dit al toegankelijk maken, maar bij oudere niet. Dit heeft er waarschijnlijk mee te maken dat veel oudere browser geen ingebouwde tijd en agenda display hebben waarin je deze data kan selecteren.

# Testen van functionaliteit

Ik heb mijn website op browserstack getest op verschillende devices. Hierbij is het doel dat de website 'acceptabel' is, dus functioneel en vertouwelijk



### Iphone 7 | Safari


<img width="375" alt="Scherm­afbeelding 2024-04-05 om 01 37 34" src="https://github.com/zainablfz/the-web-is-for-everyone-interactive-functionality/assets/144009548/c4f01f3b-5e59-45af-8308-f78c2a37eed4">

Hierbij doet de web