<img src="https://user-images.githubusercontent.com/112857131/198370419-750299c6-5a73-4806-a082-0578041843e9.png" width="70%">

## Problemen
1. Background and foreground colors do not have a sufficient contrast ratio.

In sommige teksten zit niet genoeg contrast waardoor het moeilijk leesbaar kan zijn. Het doel is om kleuren met beter contrast te kiezen, een handige manier om dit te doen is om in de inspector de "suggested colors" te bekijken en deze gebruiken.

<details>
<summary> Afbeeldingen </summary>
<img src="https://user-images.githubusercontent.com/112857131/198373179-d74e5d29-1900-4063-851b-f10db77b354a.png" width="50%">
<img src="https://user-images.githubusercontent.com/112857131/198373543-66ffea0e-2f42-4b67-beb9-1a647d2d3f19.png" width="50%">
<img src="https://user-images.githubusercontent.com/112857131/198373475-09b8d939-d1ed-4b4a-a264-356ddf074100.png" width="30%">
</details>


2. `<html>` element does not have a `[lang]` attribute.

Als er een lang attribute ontbreekt in het html element zal de screenreader de default taal gebruiken die is ingesteld door de gebruiker bij het opzetten van de screenreader. Bij het lezen van de pagina kan dit ervoor zorgen dat de taal van de screenreader en de taal van de pagina niet overeen komen waardoor de screenreader niet goed werkt.
Dit is makkelijk op te lossen door een lang attribute toe te voegen met daarin de taal waarin de pagina is geschreven.

3. Links do not have a discernible name.

De link tekst en alt text voor afbeeldingen moet waarneembaar zijn. Dit verbeterd de navigatie ervaring voor gebruikers van screenreaders.
Dit kan je oplossen door in dit geval de afbeeldingen een `alt` attribute te geven met daarin een tekst om de afbeeldingen te beschrijven. Deze alt tekst word namelijk gelezen door screenreaders, door hier een beschrijving van de afbeelding te zetten kunnen bijvoorbeeld ook blinde mensen erachter komen wat er te zien valt.

<details>
<summary> Afbeeldingen </summary>
<img src="https://user-images.githubusercontent.com/112857131/198376702-719dba46-0512-4bef-8bec-a2597ff8d928.png" width="50%">
</details>
