## Object
- **in class, instance creation**  
`categoryForUniclasses` `chooseUniqueClassName` `initialInstance` `isSystemDefined` `newFrom:` `officialClass` `readCarefullyFrom:`
- **accessing**  
`at:` `basicAt:` `basicSize` `bindWithTemp:` `in:` `size` `yourself`
- **testing**  
`basicType` `ifNil:` `ifNil:ifNotNil:` `ifNotNil:` `ifNotNil:ifNil:` `isColor` `isFloat` `isFraction` `isInMemory` `isInteger` `isMorph` `isNil` `isNumber` `isPoint` `isPseudoContext` `isText` `isTransparent` `isWebBrowser` `knownName` `notNil` `pointsTo:` `wantsSteps`
- **comparing**  
`=` `==` `closeTo:` `hash` `identityHash` `identityHashPrintString` `~=` `~~`
- **copying**  
`clone` `copy` `shallowCopy`
- **dependents access**  
`canDiscardEdits` `dependents` `hasUnacceptedEdits` 
- **updating**  
`changed` `changed:` `okToChange` `update:` `windowIsClosing` 
- **printing**  
`fullPrintString` `isLiteral` `longPrintString` `printString` `storeString` `stringForReadout` `stringRepresentation` 
- **class membership**  
`class` `isKindOf:` `isKindOf:orOf:` `isMemberOf:` `respondsTo:` `xxxClass` 
- **error handling** 
- **user interface**  
`addModelMenuItemsTo:forMorph:hand:` `defaultBackgroundColor` `defaultLabelForInspector` `fullScreenSize` `initialExtent` `modelWakeUp` `mouseUpBalk:` `newTileMorphRepresentative` `windowActiveOnFirstClick` `windowReqNewLabel:` 
- **system primitives**  
`asOop` `instVarAt:` `instVarNamed:` 
- **private** 
- **associating**  
`->` 
- **converting**  
`as:` `asOrderedCollection` `asString` 
- **casing**  
`caseOf:` `caseOf:otherwise:`
- **binding**  
`bindingOf:` 
- **macpal**  
`contentsChanged` `currentEvent` `currentHand` `currentWorld` `flash` `instanceVariableValues` `scriptPerformer` 
- **flagging**  
`flag:` 
- **translation support** 
- **objects from disk** 
- **finalization**

## Boolean, True, False, UndefinedObject

- **logical operations**  
`&` `eqv:` `not` `xor:` `|`
- **controlling**  
`and:` `ifFalse:` `ifFalse:ifTrue:` `ifTrue:` `ifTrue:ifFalse:` `or:`
- **copying** 
- **testing**  
`isEmptyOrNil`

## Behavior
- **initialize-release**
- **accessing**  
`compilerClass` `decompilerClass` `evaluatorClass` `format` `methodDict` `parserClass` `sourceCodeTemplate` `subclassDefinerClass`
- **testing**  
`instSize` `instSpec` `isBits` `isBytes` `isFixed` `isPointers` `isVariable` `isWeak` `isWords`
- **copying**
- **printing**  
`defaultNameStemForInstances` `printHierarchy`
- **creating class hierarchy**
- **creating method dictionary**
- **instance creation**  
`basicNew` `basicNew:` `new` `new:`
- **accessing class hierarchy**  
`allSubclasses` `allSubclassesWithLevelDo:startingLevel:` `allSuperclasses` `subclasses` `superclass` `withAllSubclasses` `withAllSuperclasses`
- **accessing method dictionary**  
`allSelectors` `changeRecordsAt:` `compiledMethodAt:` `compiledMethodAt:ifAbsent:` `firstCommentAt:` `lookupSelector:` `selectors` `selectorsDo:` `selectorsWithArgs:` `
- **slow but useful ->**  
`sourceCodeAt:` `sourceCodeAt:ifAbsent:` `sourceMethodAt:` `sourceMethodAt:ifAbsent:`
- **accessing instances and variables**  
`allClassVarNames` `allInstVarNames` `allSharedPools` `classVarNames` `instVarNames` `instanceCount` `sharedPools` `someInstance` `subclassInstVarNames`
- **testing class hierarchy**  
`inheritsFrom:` `kindOfSubclass`
- **testing method dictionary**  
`canUnderstand:` `classThatUnderstands:` `hasMethods` `includesSelector:` `whichClassIncludesSelector:` `whichSelectorsAccess:` `whichSelectorsReferTo:` `whichSelectorsReferTo:special:byte:` `whichMethodsStoreInto:`
- **enumerating**
- **user interface**
- **private**  
`indexIfCompact`