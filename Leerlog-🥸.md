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