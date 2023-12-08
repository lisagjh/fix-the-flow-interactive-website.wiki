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

Eerste versie van de [wireflow](https://github.com/lisagjh/fix-the-flow-wireflow/wiki/2.-Ontwerpen-%E2%9C%8F%EF%B8%8F#wirelfow-v1) geschetst 


#### 📅 6-12-2023

werkende search bar gemaakt met [deze 'tutorial'](https://www.youtube.com/watch?v=IM3Nt20KkNc&ab_channel=HowToDev).
Ik snap het nog niet helemaal, vooral de block en none dingen zijn nog erg vaag. Hier ga ik nog meer aandacht aan besteden om het wel te begrijpen.

```js

const searchInput = document.getElementById('searchInput');
const lists = document.querySelectorAll('#list li');
const searchIcon = document.getElementById('searchIcon')
const xmarkIcon = document.getElementById('closeIcon')

const updateDisplay = () => {
  const searchTerm = searchInput.value.trim().toLowerCase();
  xmarkIcon.style.display = searchTerm ? 'block' : 'none';
  searchIcon.style.display = searchTerm ? 'none' : 'block'

  lists.forEach(item => {
    const languageName = item.textContent.toLowerCase();
    item.style.display = languageName.includes(searchTerm) ? 'block' : 'none' ;
  });
}

searchInput.addEventListener('input', updateDisplay);

xmarkIcon.addEventListener('click', () => {
  searchInput.value = '';
  updateDisplay();
});
```


