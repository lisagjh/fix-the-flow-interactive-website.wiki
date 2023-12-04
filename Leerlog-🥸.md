## 📅  4-12-23

vanmiddag heb ik de eerste knopjes gemaakt. zoals deze. de animatie heb ik gemaakt met behulp van [webcode.tools](https://webcode.tools/css-generator/keyframe-animation), want hier ben ik nog niet heel goed in. 

```css
a:nth-of-type(2) {
  background-color: var(--highlight-secondary);
  color: var(--secondary);
  border: var(--secondary);
}

.jelloHor {
  animation: jelloHor 2.5s ease 0s normal forwards;
}

@keyframes jelloHor {
	0% {
		transform: scale3d(1, 1, 1);
	}

	30% {
		transform: scale3d(1.25, 0.75, 1);
	}

	40% {
		transform: scale3d(0.75, 1.25, 1);
	}

	50% {
		transform: scale3d(1.15, 0.85, 1);
	}

	65% {
		transform: scale3d(0.95, 1.05, 1);
	}

	75% {
		transform: scale3d(1.05, 0.95, 1);
	}

	100% {
		transform: scale3d(1, 1, 1);
	}
}
```

```js
const jelloBtn = document.querySelector('a:nth-of-type(2)')

jelloBtn.addEventListener('mouseover', function() {
  jelloBtn.classList.add('jelloHor')
})

jelloBtn.addEventListener('mouseout', function() {
  jelloBtn.classList.remove('jelloHor')
})
```