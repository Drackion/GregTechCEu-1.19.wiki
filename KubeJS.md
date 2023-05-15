## GTCEU Kubejs Scripts
### Startup Scripts

Element Creation
```js
GTCEuStartupEvents.registry('gtceu:element', event => {
event.create(27, 177, -1, null, 'test_element', 'test', false);
})
```