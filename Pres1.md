```Smalltalk
UnixProcess forkHeadlessSqueakAndDoThenQuit:
    [OSProcess thisOSProcess stdOut nextPutAll: 'hello world!'; nextPut: Character lf]
```

```Smalltalk
RemoteTask do: [2 + 2] whenComplete: [ :result | Transcript show: result ]
```

```Smalltalk
RemoteTask
    do: [ MethodFinder methodFor: #( (4 3) 7  (0 5) 5  (5 5) 10 ) ]
    whenComplete: [ :result | Transcript show: result ]]]
```