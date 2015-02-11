```Smalltalk
"And now: squeak goodness!"
[ True become: False ] on: Error do: [ :x | Object become: UndefinedObject ].
self yourself ifNil: [ ^self ].
```