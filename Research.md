## Exploring MethodFinder
* Which classes are considered and why these?
* Create list of all possible input formats including examples
* Are there constraints (Array boundaries, CamelCase etc.)?

## Practical usage of MethodFinder
* Real projects (example: SWA/SWT projects)
* For each project:
    * What is the domain?
    * Create list of applicable examples of using the MethodFinder. What would be input/output?
    * Create list of "nice2have" abilities of MethodFinder. What would be input/output?

### ReverseBomberman
##### Where MethodFinder was sufficient
##### Where MethodFinder was insufficient

## MethodFinder 2.0 - Ideas
* Input-only - suggest results + preview results (If you are not sure about which kind of output should/will be generated (URL or String or File-Object or etc.)) 
* Avoid white-listing. How do we spawn/fork a new VM to get a safe environment for example-driven execution without damaging the main VM by side-effects. (via OSProcess?!)
* Nested, indirect evaluation, "chaining" (input: (4 2 1) 7 -> e.g.: find "4 * 2 - 1". Link "C:\bla.txt" -> asURL -> asFile
    * Idea: use chaining only if first direct run does not find a method