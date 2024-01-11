# Analyseren

De interactie die ik wil maken bij dit element is een "Grow" interactie bij een Click event.

# Ontwerpen

De schets van de interactie en feedback/forward die ik de gebruiker wilt geven met javascript en css;

![20231212_162909](https://github.com/Khdulkadir/fix-the-flow-ui-events/assets/144004145/06ccd71e-6fec-44ae-b6ce-321a7bfac845)


# Bouwen

CSS: 

```
.grow {
  animation-name: grow;
  animation-timing-function: cubic-bezier(0.28, 0.84, 0.42, 1);
  animation-duration: 1.2s;
  animation-iteration-count: 1;
}

@keyframes grow {
  0% {
    transform: scale(1); /* Initial size */
  }
  50% {
    transform: scale(1.2); /* Slightly larger size */
  }
  100% {
    transform: scale(1); /* Return to original size */
  }
}
```

Javascript: 
```
let interaction2 = document.querySelector("a:nth-of-type(1)");

interaction2.addEventListener("click", GrowHandlerClick);
interaction2.addEventListener("animationend", GrowHandlerClick);

function GrowHandlerClick() {
  interaction2.classList.toggle("grow");
}

```


# Integreren

Ik heb de element online gezet op Github Pages.
Ik ben begonnen met het implementeren van deze lay-out door eerst een schets te maken en te bedenken welke interacties ik wilde. Daarna heb ik met behulp van @keyframes in CSS de gewenste interacties uitgewerkt en deze gekoppeld aan JavaScript via de [addEventListener("click")]. Dit proces verliep meteen soepel.

# Testen

Ik heb het getest via GitHub Pages en het werkt goed.