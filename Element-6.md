# Analyseren

De interactie die ik wil maken bij dit element is een "Fly" interactie bij een Keydown (F) event.

# Ontwerpen

De schets van de interactie en feedback/forward die ik de gebruiker wilt geven met javascript en css;

![20231212_162949](https://github.com/Khdulkadir/fix-the-flow-ui-events/assets/144004145/13aeb929-ec84-4c2e-aec6-d033f3f567fc)


# Bouwen

CSS: 

```
.fly {
  animation-name: fly;
  animation-timing-function: cubic-bezier(0.28, 0.84, 0.42, 1);
  animation-duration: 1.2s;
  animation-iteration-count: 1;
}

@keyframes fly {
  0% {
    transform: translateX(0vw); /* Move across the screen */
  }
  50% {
    transform: translateX(100vw); /* Move across the screen */
  }
  100% {
    transform: translateX(0vw);
  }
}

```

Javascript: 
```
let interaction6 = document.querySelector("a:nth-of-type(5)");

document.addEventListener("keydown", function (event) {
  if (event.key === "f") {
    FlyHandler();
  }
});
interaction6.addEventListener("animationend", FlyHandler);

function FlyHandler() {
  interaction6.classList.toggle("fly");
}

```


# Integreren

Ik heb de element online gezet op Github Pages.
Ik ben begonnen met het implementeren van deze lay-out door eerst een schets te maken en te bedenken welke interacties ik wilde. Daarna heb ik met behulp van @keyframes in CSS de gewenste interacties uitgewerkt en deze gekoppeld aan JavaScript via de [addEventListener("keydown")]. Dit proces verliep meteen soepel.

# Testen

Ik heb het getest via GitHub Pages en het werkt goed.