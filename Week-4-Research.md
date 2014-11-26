### Presentation planning
![](https://docs.google.com/uc?export=download&id=0B8pjqiBNg5DUa0twcGZCdW1obVE) 

### Feedback from presentation

- Forking: 
  - On windows use Cygwin, improve OSProcess
  - Use Sandboxing, disable File IO (otherwise the changes file can get corrupted)
- Use cases: As SWA students:
  - Check out file IO standard patterns
  - How to use the method finder (or similar) within the debugging environment
- Search for method side-effects by static code analysis
- Check how granular the finding protocol needs to be (check for 1..x transitive methods, patterns etc.)
- Use Vivide to program in a certain live context (like debugger)
- Rank the suggestions for methods (or whatever we suggest)
- Cue: Expert Systems

### Feedback from Ted

- Scratch -> GP (new project) offer our results to this new community?
- checking if methods have side effects is generally problematic
- [R method finder ->](http://www.vpri.org/pdf/rn2013002_locatr.pdf)
- think about what happens when no answer is available? (from the system -> from stackoverflow -> from mailinglist -> generally fuzzy search on google...)
- recognize code changes through hashing
- current status of method finder:
  - permutates args and includes possibly missing constants
  - searches a broader field of solutions (also constants, simple transitivity by appending unary messages)
- LOOM VM (?)