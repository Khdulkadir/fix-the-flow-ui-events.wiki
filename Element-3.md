# Analyseren

De interactie die ik wil maken bij dit element is een "Shrink" interactie bij een Click event.

# Ontwerpen

De schets van de interactie en feedback/forward die ik de gebruiker wilt geven met javascript en css;

![20231212_162930](https://github.com/Khdulkadir/fix-the-flow-ui-events/assets/144004145/51c1b104-a543-4794-8cca-fc6ec74cc79f)


# Bouwen

CSS: 

```
.shrink {
  animation-name: shrink;
  animation-timing-function: cubic-bezier(0.28, 0.84, 0.42, 1);
  animation-duration: 1.2s;
  animation-iteration-count: 1;
}

@keyframes shrink {
  0% {
    transform: scale(1); /* Initial size */
  }
  50% {
    transform: scale(0.8); /* Slightly smaller size */
  }
  100% {
    transform: scale(1); /* Return to original size */
  }
}
```

Javascript: 
```
let interaction3 = document.querySelector("a:nth-of-type(2)");

interaction3.addEventListener("click", ShrinkHandler);
interaction3.addEventListener("animationend", ShrinkHandler);

function ShrinkHandler() {
  interaction3.classList.toggle("shrink");
}

```


# Integreren

Ik heb de element online gezet op Github Pages.
Ik ben begonnen met het implementeren van deze lay-out door eerst een schets te maken en te bedenken welke interacties ik wilde. Daarna heb ik met behulp van @keyframes in CSS de gewenste interacties uitgewerkt en deze gekoppeld aan JavaScript via de [addEventListener("click")]. Dit proces verliep meteen soepel.

# Testen

Ik heb het getest via GitHub Pages en het werkt goed.