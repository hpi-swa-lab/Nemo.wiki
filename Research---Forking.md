*Generally: On windows, compile with Cygwin to have forking abilities ;)*

### In Package: OSProcess-Unix

Output to console:

```Smalltalk
UnixProcess forkHeadlessSqueakAndDoThenQuit:
    [OSProcess thisOSProcess stdOut nextPutAll: 'hello world!'; nextPut: Character lf]
```

### In Package: CommandShell-Piping

Installation (via Metacello):

```Smalltalk
ConfigurationOfCommandShell load
```
Simple:

```Smalltalk
RemoteTask do: [2 + 2] whenComplete: [ :result | Transcript show: result ]
```

With inspection:

```Smalltalk
(RemoteTask do: [2 + 2] whenComplete: [ :result | result inspect ]) inspect
```

With crash in VM:

```Smalltalk
(RemoteTask do: [nil become: false] whenComplete: [ :result | result inspect ]) inspect
```

### Performance

*Generally speaking, this stuff only reliably works on a Unix system (read: It does not work on Windows). Plus, on Unix systems, the VM will simply break after a certain count of parallel forks - which is not connected to any system limitations but rather something squeak internal...*

```Smalltalk
"Use the high level abstraction for remote stuff...:"
100 timesRepeat: [
	RemoteTask 
		do: [MethodFinder methodFor: #( (4 3) 7  (0 5) 5  (5 5) 10)]
		whenComplete: [ :result | Transcript show: result ]]

"Use the lower level stuff (no serialization, almost all primitive calls):"
100 timesRepeat: [
	UnixProcess forkHeadlessSqueakAndDoThenQuit:
		[OSProcess thisOSProcess stdOut 
			nextPutAll: (MethodFinder methodFor: #( (4 3) 7  (0 5) 5  (5 5) 10));
			nextPut: Character lf]]

"Should still work without breaking the image:"
MessageTally spyOn: [
	5 timesRepeat: [
		UnixProcess forkHeadlessSqueakAndDoThenQuit:
			[OSProcess thisOSProcess stdOut 
				nextPutAll: (MethodFinder methodFor: #( (4 3) 7  (0 5) 5  (5 5) 10));
				nextPut: Character lf]]]

"Should still work without breaking the image:"
MessageTally spyOn: [
	5 timesRepeat: [
		RemoteTask 
			do: [MethodFinder methodFor: #( (4 3) 7  (0 5) 5  (5 5) 10)]
			whenComplete: [ :result | Transcript show: result ]]]
```

### Simple custom implementation using Sight-Concurrent

*This is probably not what we want - the given block probably gets executed in the current scope...*

```Smalltalk
"The util class"
ScUtil class
	instanceVariableNames: ''

"The class-level util method"
do: aGivenBlock whenComplete: aResultBlock
	"The given block should have no parameters, 
	the result block should take exactly one parameter."

	^aResultBlock cull: ((ScResponse basicNew contents: (aGivenBlock cull: nil)) contents)


"In workspace do:"
MessageTally spyAllOn: [
	100 timesRepeat: [
		ScUtil 
			do: [ MethodFinder methodFor: #( (4 3) 7  (0 5) 5  (5 5) 10 ) ]
			whenComplete: [ :result | Transcript show: result ]]]
```