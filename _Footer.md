```Smalltalk
[true become: false] on: Error do: [ :x | nil become: Object new ]
```