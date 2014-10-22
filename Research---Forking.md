### In Package: OSProcess-Unix

Output to console:

```Smalltalk
UnixProcess forkHeadlessSqueakAndDoThenQuit:
    [OSProcess thisOSProcess stdOut nextPutAll: 'hello world!'; nextPut: Character lf]
```

### In Package: CommandShell-Piping

Simple:

```Smalltalk
RemoteTask do: [2 + 2] whenComplete: [ :result | Transcript show: result ]
```

With inspection:

```Smalltalk
(RemoteTask do: [2 + 2] whenComplete: [ :result | result inspect ]) inspect
```