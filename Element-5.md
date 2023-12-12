# Analyseren

De interactie die ik wil maken bij dit element is een "Jiggle" interactie bij een Double Click event.

# Ontwerpen

De schets van de interactie en feedback/forward die ik de gebruiker wilt geven met javascript en css;

![20231212_162944](https://github.com/Khdulkadir/fix-the-flow-ui-events/assets/144004145/da790c5e-c919-4646-ba70-81a223c15c69)


# Bouwen

CSS: 

```
jiggle {
  animation-name: jiggle;
  animation-timing-function: cubic-bezier(0.28, 0.84, 0.42, 1);
  animation-duration: 1.2s;
  animation-iteration-count: 1;
}

@keyframes jiggle {
  0% {
    transform: rotate(-5deg); /* Rotate left */
  }
  50% {
    transform: rotate(5deg); /* Rotate right */
  }
  100% {
    transform: rotate(-5deg); /* Return to initial rotation */
  }
}
```

Javascript: 
```
let interaction5 = document.querySelector("a:nth-of-type(4)");

interaction5.addEventListener("dblclick", JiggleHandler);
interaction5.addEventListener("animationend", JiggleHandler);

function JiggleHandler() {
  interaction5.classList.toggle("jiggle");
}

```


# Integreren

Ik heb de element online gezet op Github Pages.
Ik ben begonnen met het implementeren van deze lay-out door eerst een schets te maken en te bedenken welke interacties ik wilde. Daarna heb ik met behulp van @keyframes in CSS de gewenste interacties uitgewerkt en deze gekoppeld aan JavaScript via de [addEventListener("DblClick")]. Dit proces verliep meteen soepel.

# Testen

Ik heb het getest via GitHub Pages en het werkt goed.