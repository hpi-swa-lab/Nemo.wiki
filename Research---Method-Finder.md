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

## ClassDescription
- **initialize-release** 
- **accessing**  
`classVersion` `isMeta` `name` `theNonMetaClass`
- **copying** 
- **printing**  
`classVariablesString` `instanceVariablesString` `sharedPoolsString`
- **instance variables**  
`checkForInstVarsOK:`
- **method dictionary** 
- **organization**  
`category` `organization` `whichCategoryIncludesSelector:`
- **compiling**  
`acceptsLoggingOfCompilation` `wantsChangeSetLogging`
- **fileIn/Out**  
`definition`
- **private**

## Class
- **initialize-release** 
- **accessing**  
`classPool`
- **testing**
- **copying** 
- **class name** 
- **instance variables** 
- **class variables**  
`classVarAt:` `classVariableAssociationAt:`
- **pool variables** 
- **compiling** 
- **subclass creation** 
- **fileIn/Out** 

## Metaclass
- **initialize-release** 
- **accessing**  
`isSystemDefined` `soleInstance`
- **copying**  
- **instance creation**  
- **instance variables**   
- **pool variables**  
- **class hierarchy**   
- **compiling**
- **fileIn/Out**   
`nonTrivial`

## Context, BlockContext
- **receiver**  
`client` `method` `receiver` `tempAt:`
- **debugger access**  
`pc` `selector` `sender` `shortStack` `sourceCode` `tempNames` `tempsAndValues`
- **controlling**   
- **printing**  
- **system simulation** 
- **initialize-release** 
- **accessing**  
`hasMethodReturn` `home` `numArgs`
- **evaluating**  
`value` `value:ifError:` `value:value:` `value:value:value:` `value:value:value:value:` `valueWithArguments:`
- **controlling**   
- **scheduling**   
- **instruction decoding**   
- **printing**  
- **private**   
- **system simulation**  
`value:`

## Message
- **inclass, instance creation**  
`selector:` `selector:argument:` `selector:arguments:`
- **accessing**  
`argument` `argument:` `arguments` `sends:`
- **printing**  
- **sending**
- **private**  
`setSelector:arguments:`

## Magnitude
- **comparing**  
`<` `<=` `>` `>=` `between:and:`
- **testing**  
`max:` `min:` `min:max:`

## Date, Time
- **in class, instance creation**  
`fromDays:` `fromSeconds:` `fromString:` `newDay:month:year:` `newDay:year:` `today`
- **in class, general inquiries**  
`dateAndTimeNow` `dayOfWeek:` `daysInMonth:forYear:` `daysInYear:` `firstWeekdayOfMonth:year:` ``indexOfMonth: leapYear: nameOfDay: nameOfMonth:
- **accessing**  
`day` `leap` `monthIndex` `monthName` `weekday` `year`
- **arithmetic**  
`addDays:` `subtractDate:` `subtractDays:`
- **comparing**
- **inquiries**  
`dayOfMonth` `daysInMonth` `daysInYear` `daysLeftInYear` `firstDayOfMonth` `previous:`
- **converting**  
`asSeconds`
- **printing**   
`mmddyyyy` `printFormat:`
- **private**  
`weekdayIndex`
- **in class, instance creation**  
`fromSeconds:` `now`
- **in class, general inquiries**  
`dateAndTimeFromSeconds:` `dateAndTimeNow` `millisecondClockValue` `millisecondsToRun:` `totalSeconds`
- **accessing**  
`hours` `minutes` `seconds`
- **arithmetic**  
`addTime:` `subtractTime:`
- **comparing**
- **printing**  
`intervalString` `print24`
- **converting**
- **private**

## Number
- **in class**  
`readFrom:base:`
- **arithmetic**  
`*` `+` `-` `/` `//` `\\` `abs` `negated` `quo:` `reciprocal` `rem:`
- **mathematical functions**  
`arcCos` `arcSin` `arcTan` `arcTan:` `cos` `exp` `floorLog:` `ln` `log` `log:` `raisedTo:` `raisedToInteger:` `sin` `sqrt` `squared tan`
- **truncation and round off**  
`ceiling` `detentBy:atMultiplesOf:snap:` `floor` `roundTo:` `roundUpTo:` `rounded` `truncateTo:` `truncated`
- **comparing**
- **testing**  
`even` `isDivisibleBy:` `isInfinite` `isNaN` `isZero` `negative` `odd` `positive` `sign` `strictlyPositive`
- **converting**  
`@` `asInteger` `asNumber` `asPoint` `asSmallAngleDegrees` `degreesToRadians` `radiansToDegrees`
- **intervals**  
`to:` `to:by:`
- **printing**  
`printStringBase:` `storeStringBase:`

## Integer
- **in class**  
`primesUpTo:`
- **testing**  
`isPowerOfTwo`
- **arithmetic**  
`alignedTo:`
- **comparing**
- **truncation and round off**  
`atRandom` `normalize`
- **enumerating**  
`timesRepeat:`
- **mathematical functions**  
`degreeCos` `degreeSin` `factorial` `gcd:` `lcm:` `take:`
- **bit manipulation**  
`<<` `>>` `allMask:` `anyMask:` `bitAnd:` `bitClear:` `bitInvert` `bitInvert32` `bitOr:` `bitShift:` `bitXor:` `lowBit` `noMask:`
- **converting**  
`asCharacter` `asColorOfDepth:` `asFloat` `asFraction` `asHexDigit`
- **printing**  
`asStringWithCommas` `hex` `hex8` `radix:`
- **system primitives**  
`lastDigit` `replaceFrom:to:with:startingAt:`
- **private**  
- **benchmarks** 