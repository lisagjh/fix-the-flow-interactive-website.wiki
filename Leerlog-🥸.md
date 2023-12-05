#### 📅  4-12-23

vandaag heb ik de eerste interacties toegevoegd aan de buttons in de ui deeltaak. zoals deze. de animatie heb ik gemaakt met behulp van [webcode.tools](https://webcode.tools/css-generator/keyframe-animation), want hier ben ik nog niet heel goed in. 


```js
// maakt een object van het a element
const jelloBtn = document.querySelector('a:nth-of-type(2)')

// addEventListener > welk event > wat moet er gebeuren = voegt class toe aan het element
jelloBtn.addEventListener('mouseover', function() {
  jelloBtn.classList.add('jelloHor')
})

jelloBtn.addEventListener('mouseout', function() {
  jelloBtn.classList.remove('jelloHor')
})
```

#### 📅 5-12-2023

Eerste versie van de [wireflow](https://github.com/lisagjh/fix-the-flow-wireflow/wiki/2.-Ontwerpen-%E2%9C%8F%EF%B8%8F#wirelfow-v1) geschetst -> moet nog feedback van 2e jaars op krijgen


