# Kadabra-JS APIs' Breaking Changes

## From `Factory.ts`

- function `GetOrNewClass` is now called `getOrNewClass`
- function `NewClass` is now called `newClass`
- function `GenerateFunctionalInterface` is now called `generateFunctionalInterface`

## From `Metrics.ts`

- function `Main` is now called `main`
- function `Extract` is now called `extract`
- function `merge` is now called `mergeReports`
- function `ReportType` is now called `reportType`
- function `ReportMethod` is now called `reportMethod`
- function `ProcessBody` is now called `processBody`
- function `ProcessStatement` is now called `processStatement`
- Created 3 interfaces for the metrics: `MetricsReport`, `TypeReport` and `MethodReport`
- Eliminated 3 functions that were internally called: `ProcessBodyFrom`, `ProcessIfElse` and `ProcessSwitch`

## From `Transform.ts`

- function `ExtractToField` is now called `extractToField`
- function `NewMappingClass` is now called `newMappingClass`
- function `NewFunctionalMethodCaller2` is now called `newFunctionalMethodCaller`

## From `Types.ts`

- var `KTypes` is now a class
- function `toWrapper` is now a static method from the class `KTypes`
- function `isPrimitive` is now a static method from the class `KTypes`
- var `Types` is now an enum

## From `Utils.ts`

- function `ShowAST` is now called `showAST`
- function `ConvertPrimitive` is now called `convertPrimitive`
- function `PrintOnMain` is now called `printOnMain2`
- function `BeforeExitMain` is now called `beforeExitMain`
- function `BeforeExit` is now called `beforeExit`
- function `APINames` is now called `getAPINames`
- function `IntegerProperty` is now called `integerProperty`
- function `GetMethod` is now called `getMethod`
- function `GetClass` is now called `getClass`
- Eliminated function `selectMethods`

## From `monitor/Counter.ts`

- function `NewCounter` now returns an object without the property `$counter`, as the value being returned was never initialized
- functions `GetCountingMonitor` and `NewCountingMonitor` now return a value of type `Class` instead of an object with that single value as a property

## From `monitor/CounterList.ts`

- functions `GetCountingMonitorList` and `NewCountingMonitorList` now return a value of type `Class` instead of an object with that single value as a property
