## Keyboard

De site toont geen problemen bij het testen met de keyboard. "Tabben" door de site gaat zo goed als perfect. Het huidige element is altijd aangegeven met een visual focus style.<br>
De volgorde waarin je door de site tabt is hetzelfde als de visuele layout van de site.<br>
Er zijn geen onzichtbare elementen waarop gefocussed word.

<details>
<summary> Afbeeldingen </summary>
<img src="https://user-images.githubusercontent.com/112857131/198382017-e831b036-eb31-4292-a62d-4f24c0744b61.png"><br>
<img src="https://user-images.githubusercontent.com/112857131/198382058-220b5ddb-e57a-401f-8783-344f1ad1d7c8.png"><br>
<img src="https://user-images.githubusercontent.com/112857131/198381910-a4f83249-135d-414d-9c3f-09c856bd9d15.png"><br>
<img src="https://user-images.githubusercontent.com/112857131/198381955-e9ec4ca4-ceca-47e8-862c-61e1a7cec408.png"><br>
</details>

## Screenreader

De site is niet goed functioneel met de screenreader dit komt omdat veel afbeeldingen het "alt" attribuut missen en veel linkjes geen of een onjuiste "aria-label" attribuut hebben, omdat deze attributen missen word door de screenreader vaak een file naam of iets dergelijks gelezen. Ook is de volgorde van informatie niet correct.

## Interactive Elements

Met het blote oog is het op de site niet helemaal duidelijk waar je wel en waar je niet op kan klikken. Dit kun je alleen onderscheiden van elkaar met de muis, alle elementen hebben hebben een hover state die de cursor verandert wanneer je op een klikbaar element hovered.

## Headings and Landmarks

Als je naar de code kijkt zul je zien dat er niet veel gebruikt is gemaakt van landmarks, maar vooral van div elementen. Een paar van deze div elementen zouden vervangen kunnen worden door landmarks zoals `<nav>` en `<footer>`.<br>
Ook heb ik gebruik gemaakt van de <a href="https://chrome.google.com/webstore/detail/web-developer/bfbameneiokkgbdmiekhjnmfkcnldhhm"> web developer </a> tool waaruit bleek dat er wel gebruik is gemaakt van `<h2>` en `<h3>` headings.

<details>
<summary> Afbeeldingen </summary>
<img src="https://user-images.githubusercontent.com/112857131/198407003-3efc310a-fa9c-4001-b904-23d3c425000b.png" width="50%">
<img src="https://user-images.githubusercontent.com/112857131/198406943-c9a7bc23-c0bf-4244-98f7-45b62556a186.png" width="50%">
</details>
