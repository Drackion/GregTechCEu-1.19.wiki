## GTCEU Kubejs Scripts
### Startup Scripts

Element Creation
```js
GTCEuStartupEvents.registry('gtceu:element', event => {
event.create(27, 177, -1, null, 'test_element', 'test', false);
})
```

Material Creation
```js
GTCEuStartupEvents.registry('gtceu:material', event => {
event.create("fluix")
.gem(1)
.element(GTElements.get("test_element"))
.color(0x7a14f7)
.iconSet(GTMaterialIconSet.CERTUS)
.flags(GTMaterialFlags.GENERATE_FINE_WIRE)
.buildAndRegister();
})
```

Recipe Type Creation