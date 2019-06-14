Some people are wondering why darq/LINQ even needs to exist, as the built-in `Iterable` type already has a bunch of manipulation methods that also support lazy execution.

In a nutshell, it's because the built-in methods of `Iterable` can't do everything that LINQ can do. In fact, of the 50 methods that darq provides, `Iterable` doesn't have an equivalent for 26 of them. Of the other 24, 5 of them combine the functionality of 2 other `Iterable` methods, and 2 of them only have an equivalent in the sense you can duplicate the functionality but the code would be less concise and the intention less clear. (For example, you  can use `reduce` or `fold` to duplicate the behavior of `sumE`, but you have to explicitly describe the summing operation and the intention to sum is lost in the language of the code.) That means that, out of 50 methods in darq, only 19 could be described as "redundant". That's a %163 percent increase in functionality over vanilla `Iterable`.

Here's a list of all the methods that are present in darq. Next to them, I've listed the `Iterable` method that most closely corresponds to it, if any.

| darq Method               | `Iterable` method  |
| ------------------------- |--------------------|
| aggregateE                | reduce/fold |
| allE                      | every |
| anyE                      | any |
| appendE                   | ***NONE*** |
| averageE                  | ***NONE*** |
| castE                     | cast |
| concatE                   | followedBy |
| containsE                 | contains |
| countE                    | length |
| defaultIfEmptyE           | ***NONE*** |
| distinctE                 | ***NONE*** |
| elementAtE                | elementAt |
| elementAtOrDefaultE       | ***NONE*** |
| exceptE                   | where (sort of, less clear intention) |
| firstE                    | first/firstWhere |
| firstOrDefaultE           | ***NONE*** |
| groupByE                  | ***NONE*** |
| groupByValueE             | ***NONE*** |
| groupJoinE                | ***NONE*** |
| groupSelectE              | ***NONE*** |
| groupSelectValueE         | ***NONE*** |
| intersectE                | ***NONE*** |
| joinE                     | ***NONE*** (`join` in `Iterable` joins elements into a string rather than joining two collections by key) |
| lastE                     | last/lastWhere |
| lastOrDefaultE            | ***NONE*** |
| maxE                      | ***NONE*** |
| minE                      | ***NONE*** |
| ofTypeE                   | whereType |
| orderByE                  | ***NONE*** |
| orderByDescendingE        | ***NONE*** |
| prependE                  | ***NONE*** |
| reverseE                  | ***NONE*** |
| selectE                   | map |
| selectManyE               | expand |
| sequenceEqualE            | ***NONE*** |
| singleE                   | single/singleWhere |
| singleOrDefaultE          | ***NONE*** |
| skipE                     | skip |
| skipWhileE                | skipWhile |
| sumE                      | reduce/fold (sort of, less clear intention) |
| takeE                     | take |
| takeWhileE                | takeWhile |
| thenByE                   | ***NONE*** |
| thenByDescendingE         | ***NONE*** |
| toListE                   | toList |
| toMapE                    | asMap |
| toSetE                    | toSet |
| unionE                    | ***NONE*** |
| whereE                    | where |
| zipE                      | ***NONE*** |