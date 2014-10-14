## Class Overview

**Remarks**  
_This page was created from the `initialize`, `initialize2` and `initialize3` methods of the Method finder. These methods define a whitelist of functions that might be tested more or less safely since they have no sideffects or only affect the receiver. Since `initialize3` is empty, it is assumed to be the place to fill with own methods._

- [Object](#object)
- [Boolean True False UndefinedObject](#boolean-true-false-undefinedobject)
- [Behavior](#behavior)
- [ClassDescription](#classdescription)
- [Class](#class)
- [Metaclass](#metaclass)
- [Context BlockContext](#context-blockcontext)
- [Message](#message)
- [Magnitude](#magnitude)
- [Date Time](#date-time)
- [Number](#number)
- [Integer](#integer)
- [SmallInteger LargeNegativeInteger LargePositiveInteger](#smallinteger-largenegativeinteger-largepositiveinteger)
- [Float](#float)
- [Fraction Random](#fraction-random)
- [Collection](#collection)
- [SequenceableCollection](#sequenceablecollection)
- [ArrayedCollection Bag](#arrayedcollection-bag)
- [Set](#set)
- [Dictionary IdentityDictionary IdentitySet](#dictionary-identitydictionary-identityset)
- [LinkedList Interval MappedCollection](#linkedlist-interval-mappedcollection)
- [OrderedCollection SortedCollection](#orderedcollection-sortedcollection)
- [Character](#character)
- [String](#string)
- [Symbol](#symbol)
- [Array](#array)
- [Array2D](#array2d)
- [ByteArray](#bytearray)
- [IntegerArray WordArray](#integerarray-wordarray)
- [Stream](#stream)
- [PositionableStream](#positionablestream)
- [ReadWriteStream](#readwritestream)
- [WriteStream](#writestream)
- [LookupKey Association Link](#lookupkey-association-link)
- [Point](#point)
- [Rectangle](#rectangle)
- [Color](#color)
- [Additional](#additional)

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

## SmallInteger, LargeNegativeInteger, LargePositiveInteger
- **arithmetic** 
- **bit manipulation**  
`highBit`` `
- **testing** 
- **comparing** 
- **copying** 
- **converting** 
- **printing** 
- **system primitives**  
`digitAt:` `digitLength`` `
- **private**  
`fromString:radix:` `digitAt:put:`

## Float
- **arithmetic**
- **mathematical functions**  
`reciprocalFloorLog:` `reciprocalLogBase2` `timesTwoPower:`
- **comparing** 
- **testing**
- **truncation and round off**  
`exponent` `fractionPart` `integerPart` `significand` `significandAsInteger`
- **converting**  
`asApproximateFraction` `asIEEE32BitWord` `asTrueFraction`
- **copying**

## Fraction, Random
- **all**  
`denominator` `numerator` `reduced` `next` `nextValue` `setNumerator:denominator:`

## Collection
- **accessing**  
`anyOne`
- **testing**  
`includes:` `includesAllOf:` `includesAnyOf:` `includesSubstringAnywhere:` `isEmpty` `isSequenceable`occurrencesOf:
- **enumerating**  
`collect:` `collect:thenSelect:` `count:` `detect:` `detect:ifNone:` `detectMax:` `detectMin:` `detectSum:`inject:into:` `reject:` `select:` `select:thenCollect:` `intersection:`
- **converting**  
`asBag` `asCharacterSet` `asSet` `asSortedArray` `asSortedCollection` `asSortedCollection:`
- **printing**
- **private**  
`maxSize`
- **arithmetic**
- **math functions**  
`average` `max` `median` `min` `range` `sum`
- **adding**  
`add:` `addAll:` `addIfNotPresent:`
- **removing**  
`remove:` `remove:ifAbsent:` `removeAll:` `removeAllFoundIn:` `removeAllSuchThat:` `remove:ifAbsent:`

## SequenceableCollection
- **comparing**  
`hasEqualElements:`
- **accessing**  
`allButFirst` `allButLast` `at:ifAbsent:` `atAll:` `atPin:` `atRandom:` `atWrap:` `fifth` `first` `fourth` `identityIndexOf:` `identityIndexOf:ifAbsent:` `indexOf:` `indexOf:ifAbsent:` `indexOf:startingAt:ifAbsent:` `indexOfSubCollection:startingAt:` `indexOfSubCollection:startingAt:ifAbsent:` `last` `second` `sixth` `third`
- **removing**
- **copying**  
`,` `copyAfterLast:` `copyAt:put:` `copyFrom:to:` `copyReplaceAll:with:` `copyReplaceFrom:to:with:` `copyUpTo:` `copyUpToLast:` `copyWith:` `copyWithout:` `copyWithoutAll:` `forceTo:paddingWith:` `shuffled` `sortBy:`
- **enumerating**  
`collectWithIndex:` `findFirst:` `findLast:` `pairsCollect:` `with:collect:` `withIndexCollect:`polynomialEval:
- **converting**  
`asArray` `asDictionary` `asFloatArray` `asIntegerArray` `asStringWithCr` `asWordArray` `reversed`
- **private**  
`copyReplaceAll:with:asTokens:` `swap:with:`

## ArrayedCollection, Bag
- **private**  
`defaultElement`
- **sorting**  
`isSorted`
- **accessing**  
`cumulativeCounts` `sortedCounts` `sortedElements` 
- **testing** 
- **adding**  
`add:withOccurrences:`
- **removing** 
- **enumerating**  
`mergeSortFrom:to:by:` `sort` `sort:` `add:` `add:withOccurrences:`
- **private**  
`setDictionary`

## Set
- **in class**  
`sizeFor:`
- **testing** 
- **adding** 
- **removing** 
- **enumerating**
- **private**  
`array` `scanFor:`
- **accessing**  
`someElement`

## Dictionary, IdentityDictionary, IdentitySet
- **accessing**  
`associationAt:` `associationAt:ifAbsent:` `at:ifPresent:` `keyAtIdentityValue:` `keyAtIdentityValue:ifAbsent:` `keyAtValue:` `keyAtValue:ifAbsent:` `keys`
- **testing**  
`includesKey:` `removeKey:` `removeKey:ifAbsent:`


## LinkedList, Interval, MappedCollection
- **in class**   
`from:to:` `from:to:by:`
- **accessing**  
`contents`
- **adding**  
`addFirst:` `addLast:`

## OrderedCollection, SortedCollection
- **accessing**  
`after:` `before:`
- **copying**  
`copyEmpty`
- **adding**   
`growSize`
- **removing** 
- **enumerating** 
- **private** 
- **accessing**  
`sortBlock`
- **adding**  
`add:after:` `add:afterIndex:` `add:before:` `addAllFirst:` `addAllLast:` `addFirst:` `addLast:`
- **removing**  
`removeAt:` `removeFirst` `removeLast`
- **accessing**  
`sortBlock:`

## Character
- **in class, instance creation**  
`allCharacters` `digitValue:` `new` `separators`
- **accessing untypeable characters**  
`backspace` `cr` `enter` `lf` `linefeed` `nbsp` `newPage` `space` `tab`
- **constants**  
`alphabet` `characterTable`
- **accessing**  
`asciiValue` `digitValue`
- **comparing**
- **testing**  
`isAlphaNumeric` `isDigit` `isLetter` `isLowercase` `isSafeForHTTP` `isSeparator` `isSpecial` `isUppercase` `isVowel` `tokenish`
- **copying**
- **converting**  
`asIRCLowercase` `asLowercase` `asUppercase`
	

## String
- **in class, instance creation**  
`crlf` `fromPacked:`
- **primitives**  
`findFirstInString:inSet:startingAt:` `indexOfAscii:inString:startingAt:`
- **internet**  
`valueOfHtmlEntity:`
- **accessing**  
`byteAt:` `endsWithDigit` `findAnySubStr:startingAt:` `findBetweenSubStrs:` `findDelimiters:startingAt:` `findString:startingAt:` `findString:startingAt:caseSensitive:` `findTokens:` `findTokens:includes:` `findTokens:keep:` `includesSubString:` `includesSubstring:caseSensitive:` `indexOf:startingAt:` `indexOfAnyOf:` `indexOfAnyOf:ifAbsent:` `indexOfAnyOf:startingAt:` `indexOfAnyOf:startingAt:ifAbsent:` `lineCorrespondingToIndex:` `lineCount` `lineNumber:` `skipAnySubStr:startingAt:` `skipDelimiters:startingAt:` `startsWithDigit`
- **comparing**  
`alike:` `beginsWith:` `caseSensitiveLessOrEqual:` `charactersExactlyMatching:` `compare:` `crc16` `endsWith:` `endsWithAnyOf:` `sameAs:` `startingAt:match:startingAt:`
- **copying**  
`copyReplaceTokens:with:` `padded:to:with:`
- **converting**  
`asByteArray` `asDate` `asDisplayText` `asFileName` `asHtml` `asLegalSelector` `asPacked` `asParagraph` `asText` `asTime` `asUnHtml` `asUrl` `asUrlRelativeTo:` `capitalized` `compressWithTable:` `contractTo:` `correctAgainst:` `encodeForHTTP` `initialIntegerOrNil` `keywords` `quoted` `sansPeriodSuffix` `splitInteger` `stemAndNumericSuffix` `substrings` `surroundedBySingleQuotes` `truncateWithElipsisTo:` `withBlanksTrimmed` `withFirstCharacterDownshifted` `withNoLineLongerThan:` `withSeparatorsCompacted` `withoutLeadingDigits` `withoutTrailingBlanks`
- **displaying** 
- **printing**
- **system primitives**  
`compare:with:collated:`
- **Celeste**  
`withCRs`
- **internet**  
`decodeMimeHeader` `decodeQuotedPrintable` `unescapePercents` `withInternetLineEndings` `withSqueakLineEndings` `withoutQuoting`
- **testing**  
`isAllSeparators` `lastSpacePosition`
- **paragraph support**  
`indentationIfBlank:`
- **arithmetic**  
`byteAt:put:` `translateToLowercase` `match:`

## Symbol
- **in class, private**  
`hasInterned:ifTrue:`
- **access**  
`morePossibleSelectorsFor:` `possibleSelectorsFor:` `selectorsContaining:` `thatStarts:skipping:`
- **accessing** 
- **comparing** 
- **copying** 
- **converting** 
- **printing** 
- **testing**  
`isInfix` `isKeyword` `isPvtSelector` `isUnary`

## Array
- **comparing** 
- **converting**  
`evalStrings`
- **printing** 
- **private**  
`hasLiteralSuchThat:`

## Array2D
- **access**  
`at:at:` `atCol:` `atCol:put:` `atRow:` `extent` `extent:fromArray:` `height` `width` `width:height:type:` `at:at:add:` `at:at:put:` `atRow:put:`

## ByteArray
- **accessing**  
`doubleWordAt:` `wordAt:` ``
- **platform independent access**  
`longAt:bigEndian:` `shortAt:bigEndian:` `unsignedLongAt:bigEndian:` `unsignedShortAt:bigEndian:`
- **converting**
`doubleWordAt:put:` `wordAt:put:` `longAt:put:bigEndian:` `shortAt:put:bigEndian:` `unsignedLongAt:put:bigEndian:` `unsignedShortAt:put:bigEndian:`


## IntegerArray, WordArray
- **RunArray**
- **in class, instance creation**  
`runs:values:` `scanFrom:`
- **accessing**  
`runLengthAt:`
- **adding** 
- **copying**
- **private**  
`runs` `values` `coalesce` `addLast:times:` `repeatLast:ifEmpty:` `repeatLastIfEmpty:`
		

## Stream  
*many operations change its state*  
- **testing**  
`atEnd`
- **accessing**  
`next:` `nextMatchAll:` `nextMatchFor:` `upToEnd` `next:put:` `nextPut:` `nextPutAll:`
- **printing**  
`print:` `printHtml:`
	

## PositionableStream
- **accessing**  
`contentsOfEntireFile` `originalContents` `peek` `peekFor:`
- **testing**
- **positioning**  
`position` `nextDelimited:` `nextLine` `upTo:` `position:` `reset` `resetContents` `setToEnd` `skip:` `skipTo:` `upToAll:`  
*Because it is so difficult to test the result of an operation on a Stream (you have to supply another Stream in the same state), we don't support Streams beyond the basics.  We want to find the messages that convert - Streams to other things.*

## ReadWriteStream
- **file status**  
`closed`
- **accessing**  
`next:` `on:`

## WriteStream
- **in class, instance creation**  
`on:from:to:` `with:` `with:from:to:		`
- **positioning**  
`resetToStart`
- **character writing**  
`crtab` `crtab:`

## LookupKey, Association, Link
- **accessing**  
`key` `nextLink` `key:` `key:value:` `nextLink:`

## Point
- **in class, instance creation**  
`r:degrees:` `x:y:`
- **accessing**  
`x` `y`
- **comparing** 
- **arithmetic** 
- **truncation and round off**
- **polar coordinates**  
`degrees` `r` `theta`
- **point functions**  
`bearingToPoint:` `crossProduct:` `dist:` `dotProduct:` `eightNeighbors` `flipBy:centerAt:` `fourNeighbors` `grid:` `nearestPointAlongLineFrom:to:` `nearestPointOnLineFrom:to:` `normal` `normalized` `octantOf:` `onLineFrom:to:` `onLineFrom:to:within:` `quadrantOf:` `rotateBy:centerAt:` `transposed` `unitVector`
- **converting**  
`asFloatPoint` `asIntegerPoint` `corner:` `extent:` `rect:`
- **transforming**  
`adhereTo:` `rotateBy:about:` `scaleBy:` `scaleFrom:to:` `translateBy:`
- **copying**
- **interpolating**  
`interpolateTo:at:`

## Rectangle
- **in class, instance creation**  
`center:extent:` `encompassing:` `left:right:top:bottom:` `merging:` `origin:corner:` `origin:extent:`
- **accessing**  
`area` `bottom` `bottomCenter` `bottomLeft` `bottomRight` `boundingBox` `center` `corner` `corners` `innerCorners` `left` `leftCenter` `origin` `right` `rightCenter` `top` `topCenter` `topLeft` `topRight`
- **comparing**
- **rectangle functions**  
`adjustTo:along:` `amountToTranslateWithin:` `areasOutside:` `bordersOn:along:` `encompass:` `expandBy:` `extendBy:` `forPoint:closestSideDistLen:` `insetBy:` `insetOriginBy:cornerBy:` `intersect:` `merge:` `pointNearestTo:` `quickMerge:` `rectanglesAt:height:` `sideNearestTo:` `translatedToBeWithin:` `withBottom:` `withHeight:` `withLeft:` `withRight:` `withSide:setTo:` `withTop:` `withWidth:`
- **testing**  
`containsPoint:` `containsRect:` `hasPositiveExtent` `intersects:` `isTall` `isWide`
- **truncation and round off**
- **transforming**  
`align:with:` `centeredBeneath:` `newRectFrom:` `squishedWithin:`
- **copying**

## Color
- **in class, instance creation**  
`colorFrom:` `colorFromPixelValue:depth:` `fromRgbTriplet:` `gray:` `h:s:v:` `r:g:b:` `r:g:b:alpha:` `r:g:b:range:`
- **named colors**  
`black` `blue` `brown` `cyan` `darkGray` `gray` `green` `lightBlue` `lightBrown` `lightCyan` `lightGray` `lightGreen` `lightMagenta` `lightOrange` `lightRed` `lightYellow` `magenta` `orange` `red` `transparent` `veryDarkGray` `veryLightGray` `veryVeryDarkGray` `veryVeryLightGray` `white` `yellow`
- **other**  
`colorNames` `indexedColors` `pixelScreenForDepth:` `quickHighLight:`
- **access**  
`alpha` `blue` `brightness` `green` `hue` `luminance` `red` `saturation`
- **equality**
- **queries**  
`isBitmapFill` `isBlack` `isGray` `isSolidFill` `isTranslucent` `isTranslucentColor`
- **transformations**  
`alpha:` `dansDarker` `darker` `lighter` `mixed:with:` `muchLighter` `slightlyDarker` `slightlyLighter` `veryMuchLighter` `alphaMixed:with:`
- **groups of shades**  
`darkShades:` `lightShades:` `mix:shades:` `wheel:`
- **printing**  
`shortPrintString`
- **other**  
`colorForInsets` `rgbTriplet`
- **conversions**  
`asB3DColor` `asColor` `balancedPatternForDepth:` `bitPatternForDepth:` `closestPixelValue1` `closestPixelValue2` `closestPixelValue4` `closestPixelValue8` `dominantColor` `halfTonePattern1` `halfTonePattern2` `indexInMap:` `pixelValueForDepth:` `pixelWordFor:filledWith:` `pixelWordForDepth:` `scaledPixelValue32`
- **private**  
`privateAlpha` `privateBlue` `privateGreen` `privateRGB` `privateRed`
- **copying**

## Additional
- **modify receiver**
`atAll:put:` `atAll:putAll:` `atAllPut:` `atWrap:put:` `replaceAll:with:` `replaceFrom:to:with:` `removeFirst` `removeLast`
- **others**
`asWords` `threeDigitName`