# Analyseren

De interactie die ik wil maken bij het eerste element is een "Jump" interactie bij een Click event.

# Ontwerpen

De schets van de interactie en feedback/forward die ik de gebruiker wilt geven met javascript en css;

![20231212_162923](https://github.com/Khdulkadir/fix-the-flow-ui-events/assets/144004145/708ca8ed-bfb0-4873-aa21-3302782a74df)


# Bouwen

CSS: 

``.jump {`
  `animation-name: jump;`
  `animation-timing-function: cubic-bezier(0.28, 0.84, 0.42, 1);`
  `animation-duration: 1.2s;`
  `animation-iteration-count: 1;`
`}`

`@keyframes jump {`
  `0% {`
    `transform: scale(1, 1) translateY(0);`
  `}`
  `10% {`
    `transform: scale(1.1, 0.9) translateY(0);`
  `}`
  `30% {`
    `transform: scale(0.9, 1.1) translateY(-5rem) rotate(10deg);`
  `}`
  `50% {`
    `transform: scale(1.05, 0.95) translateY(0);`
  `}`
  `57% {`
    `transform: scale(1, 1) translateY(-0.5rem) rotate(-2deg);`
  `}`
  `64% {`
    `transform: scale(1, 1) translateY(0);`
  `}`
  `100% {`
    `transform: scale(1, 1) translateY(0);`
  `}`
`}``

Javascript: 
`let interaction1 = document.querySelector("a:nth-of-type(12)");

interaction1.addEventListener("click", jumpHandler);
interaction1.addEventListener("animationend", jumpHandler);

function jumpHandler() {
  interaction1.classList.toggle("jump");
}`


# Integreren

Ik heb de element online gezet op Github Pages.
Ik ben begonnen met het implementeren van deze lay-out door eerst een schets te maken en te bedenken welke interacties ik wilde. Daarna heb ik met behulp van @keyframes in CSS de gewenste interacties uitgewerkt en deze gekoppeld aan JavaScript via de [addEventListener("click")]. Dit proces verliep meteen soepel.

# Testen

Ik heb het getest via GitHub Pages en het werkt goed.