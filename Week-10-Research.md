### Feedback 3rd call with Ted

_Generally: Check Ted's updates on the MF._

- Method-Finder:
  - Use special pipe syntax (or whatever) to distinguish between multiple examples for the MF
  - Try to find a way for the MF to be able to tell whether the user wants an object of a certain type as a return of the method, or whether the user wants the actual class as the return value. (e.g. `#(((a b c)) Integer) "should return e.g. #size since that returns an Integer". #((1) Integer) "should return #class since that returns the object we requested")
  - Enable copy/paste of code snippets from the code pane into the MF with it analysing and returning methods that might be usable on the variables (?)
  - How to discover collect, select and so on (Stuff that takes a block as argument) without having to actually provide that block?
  - How to go on with the several different approaches (heuristics) - Use a registry to collect and prioritize them, then abstract over them ...
  - How to describe a structure of a return value? E.g. MF -> give me everything that returns an object with a field named 'xyz'

- UI:
  - Current variables in scope should include self, super, globals etc.
  - How to limit the results in a reasonable way? How to prioritize? -> Usage in the system etc.
  - For non-compiling method fragments: Have an extra code pane that does not compile the code on save, put tries to push it to the standard code pane and then tries to compile it whenever possible, so we have compiling code for most of the time, that we can use to extract information of
  - Use the help of the debugger, then copy infos from that into our tool - to not needing to modify the debugger
  - Have the debugger be able to check-box in-scope variables and then try method finding on the selected ones

- Compile an overview of what we know about the system so far and what methods we can use to explore the system so far, so that we can combine the things in a more reasonable manner.
  - What do we have? What is still missing? How stable are the information resources we have? How easy/complex fast/slow stable/changing are they?
