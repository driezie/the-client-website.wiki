# Bouwen

Ik heb de Pagina's gebouwd met HTML en CSS & JavaScript. Met Javascript heb ik er voor gezorgd dat er een werkende navigatie menu voor de mobiel komt. In het begin wist ik niet zeker waar ik mee kon beginnen maar na te kijken naar de officiele website kreeg ik steeds meer ideeen. Ik heb 1 HTML bestand gebruikt en 1 CSS bestand omdat ik alles in 1 bestand wou hebben.

<img width="335" alt="image" src="https://github.com/driezie/the-client-website/assets/80174866/dafc9db0-838c-4bff-8aa0-624897023313">

## Codevoorbeelden

Hier is een codevoorbeeld over hoe ik de menu dropdown heb gemaakt 

```js
// Voegt een event listener toe aan alle dropdown buttons
// Dit betekent als je op een dropdown drukt dat eerst alle dropdowns worden verstopt en de dropdown die je hebt aangeklikt wordt geopend
dropdownButtons.forEach((button) => {
    button.addEventListener("click", (event) => {
        event.stopPropagation();
        const target = button.getAttribute("data-target");
        const isAlreadyOpen = !document.querySelector(target).classList.contains("hidden");
        // Gebruikt de vorige functie om vervolgens maar 1 dropdown open te hebben
        hideAllDropdowns();
        if (!isAlreadyOpen) {
            // geeft alle styling toe aan de geopende knop en dropdown en laat de svg roteren
            document.querySelector(target).classList.toggle("hidden");
            // voegt de "active" class van de gekozen dropdown toe
            button.classList.add("active");
            // voegt de rotate class toe aan de svg
            const svg = button.querySelector("svg");
            svg.classList.toggle("rotate");
        }
    });
});
```
