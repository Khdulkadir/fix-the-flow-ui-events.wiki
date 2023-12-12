# Analyseren

De interactie die ik wil maken bij dit element is een "Shrink" interactie bij een Click event.

# Ontwerpen

De schets van de interactie en feedback/forward die ik de gebruiker wilt geven met javascript en css;

![20231212_162937](https://github.com/Khdulkadir/fix-the-flow-ui-events/assets/144004145/eae43a00-703c-4020-adc7-583d9dbed152)


# Bouwen

CSS: 

```
.rotate {
  animation-name: rotate;
  animation-timing-function: cubic-bezier(0.28, 0.84, 0.42, 1);
  animation-duration: 1.2s;
  animation-iteration-count: 1;
}
@keyframes rotate {
  0% {
    transform: rotate(0deg); /* Start at 0 degrees rotation */
  }
  100% {
    transform: rotate(360deg); /* Rotate 360 degrees */
  }
}
```

Javascript: 
```
let interaction4 = document.querySelector("a:nth-of-type(3)");

interaction4.addEventListener("click", RotateHandler);
interaction4.addEventListener("animationend", RotateHandler);

function RotateHandler() {
  interaction4.classList.toggle("rotate");
}

```


# Integreren

Ik heb de element online gezet op Github Pages.
Ik ben begonnen met het implementeren van deze lay-out door eerst een schets te maken en te bedenken welke interacties ik wilde. Daarna heb ik met behulp van @keyframes in CSS de gewenste interacties uitgewerkt en deze gekoppeld aan JavaScript via de [addEventListener("click")]. Dit proces verliep meteen soepel.

# Testen

Ik heb het getest via GitHub Pages en het werkt goed.