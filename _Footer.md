```Smalltalk
[True become: False] on: Error do: [ :x | Object become: UndefinedObject ]
```