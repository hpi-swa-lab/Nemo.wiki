```Smalltalk
"And now: squeak goodness!"

True  whileTrue:  [ True  ifFalse: [ False become: True  ] ].
False whileFalse: [ False ifTrue:  [ True  become: False ] ].

[ True become: False ] on: Error do: [ :x | Object become: UndefinedObject ].

self yourself ifNil: [ ^self ].
```