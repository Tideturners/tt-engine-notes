# The Verse language
Fortnite 44.10. Checked by Claude and Gemini 2026-12-25. Written from Epic's sources only.

## Start here

1. Learn failure first: round brackets call, square brackets may fail, and a failed step undoes its changes.
2. Mark functions `<transacts>` or narrower, so that they can be used inside `if`.
3. Put changing module data in a `weak_map`; a plain `var` is refused there.
4. Give every endless loop a `Sleep` or `Await`.
5. Use `race` for time limits and for stopping work, and `spawn` only for work that must outlive its caller.
6. Import only the modules you use, and qualify a name when it clashes.
7. Avoid everything under the last heading, "Not in Fortnite yet", even when the language book shows it.

## Basics and syntax

### [VERSE-001] Everything is an expression and a block gives its last value
**Fact:** `if`, `case`, `for`, `loop` and `block` all produce a value. A block's value is its last expression, so a function needs `return` only for an early exit.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/01_expressions.md, https://raw.githubusercontent.com/verselang/book/main/docs/07_control.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-002] Verse spells its operators differently from C-style languages
**Fact:** Equality is a single `=`, inequality is `<>`, and logic is `and`, `or`, `not`. Writing `==`, `!`, `&&`, `||` or `//` is a syntax error. Comments use `#`, or `<# ... #>` for a block.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/04_operators.md, https://raw.githubusercontent.com/verselang/book/main/docs/00_overview.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-003] Names follow PascalCase for values and snake_case for types
**Fact:** The convention is PascalCase for variables, functions, fields, methods and modules, and snake_case for classes, structs, enums and interfaces. The compiler does not enforce it.
**Do:** Follow it from the first file, because it also keeps a type and a value from wanting the same name.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/00_overview.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-004] A new constant uses :=, a variable uses var with a written type
**Fact:** `X := 5` or `X:int = 5` defines a constant. `var X:int = 5` defines a variable, and its type can never be left out. In a function a `var` also needs a starting value.
**Do:** Change a variable only with `set`; `X += 1` without `set` is a syntax error.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/04_operators.md, https://raw.githubusercontent.com/verselang/book/main/docs/05_mutability.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-005] Shadowing is not allowed
**Fact:** Once a name exists, it cannot be defined again in the same scope or in any scope nested in it. `Count := 1` inside an `if` is an error when `Count` already exists outside.
**Do:** Give each value its own descriptive name, such as `StartHealth` and `CurrentHealth`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/05_mutability.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-006] Commas make a tuple and semicolons make a sequence
**Fact:** Inside parentheses, `option{}` and plain braces, `1, 2` builds a tuple while `1; 2` runs both and keeps only the last value. In `for` clauses the two mean the same, but they cannot be mixed in one clause list.
**Do:** Watch `option{A, B}`: it wraps a pair, not the last value.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/01_expressions.md, https://raw.githubusercontent.com/verselang/book/main/docs/08_failure.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-007] A long chain of operators can break the compiler's depth limit
**Fact:** An expression may nest at most 100 levels, and each operator in a chain counts as one level.
**Do:** Split generated sums or long string additions into named parts.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/01_expressions.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-008] Comparison chains must point in one direction
**Fact:** `0 <= X <= 100` checks both pairs. A successful comparison gives back its left operand. Mixing directions, as in `3 > 1 < 2`, means something else, and `1 < 3 > 2` does not parse.
**Do:** Join two different comparisons with `and`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/01_expressions.md, https://raw.githubusercontent.com/verselang/book/main/docs/04_operators.md
**API 44.10:** not an API name
**Label:** official, not tested by us

## Numbers and text

### [VERSE-009] Dividing two integers can fail and gives a rational
**Fact:** `A / B` on `int` fails when `B` is zero and otherwise yields an exact `rational`, not an `int`. `Floor` and `Ceil` turn a rational into an `int` and cannot fail.
**Do:** Write whole-number division as below. `set X /= 2` does not work on an `int`.
Not compiled yet:
```verse
SharePot(Pot:int, PlayerCount:int)<decides><transacts>:int =
    Share := Pot / PlayerCount   # fails when PlayerCount is 0
    Floor(Share)
```
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md, https://raw.githubusercontent.com/verselang/book/main/docs/04_operators.md
**API 44.10:** `Floor` and `Ceil` for `float` found in `/Verse.org/Verse`; the `rational` versions are built into the compiler and not listed there
**Label:** official, not tested by us

### [VERSE-010] Quotient and Mod are the direct integer division functions
**Fact:** `Quotient[X, Y]` and `Mod[X, Y]` work on `int` and are failable, so they take square brackets.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md, Epic's Fortnite API files (44.10)
**API 44.10:** found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [VERSE-011] An int never turns into a float by itself
**Fact:** `Count:float = 5` is an error. Multiplying by `1.0` converts it, while `int + float` is refused. An `int` compared with a `float` compiles and always fails.
**Do:** Write `MyInt * 1.0`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md, https://raw.githubusercontent.com/verselang/book/main/docs/04_operators.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-012] Turning a float into an int uses square brackets
**Fact:** `Floor`, `Ceil`, `Round` and `Int` on a `float` fail for infinity and NaN. `Round` sends ties to the even number, so `Round[2.5]` is 2.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md
**API 44.10:** found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [VERSE-013] A huge float crashes the conversion instead of failing it
**Fact:** Converting a finite `float` outside the 64-bit range with `Floor`, `Ceil`, `Round` or `Int` is a runtime error. No `if` or `or` catches it.
**Do:** Test the size first, for example `Abs(X) < 9.0e18`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md
**API 44.10:** `Floor`, `Ceil`, `Round`, `Int` found in `/Verse.org/Verse`; `Abs` is built into the compiler and not listed there
**Label:** official, not tested by us

### [VERSE-014] Keep integers inside the 64-bit range
**Fact:** The book describes two runtimes. On BPVM, integer overflow is a runtime error. On VerseVM integers can grow, but converting one beyond 64 bits to text is still a runtime error.
**Do:** Cap currencies and scores well below 9,223,372,036,854,775,807.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-015] Float division by zero gives infinity, not a failure
**Fact:** `1.0 / 0.0` is `Inf`, and `0.0 / 0.0` or `Sqrt(-1.0)` is NaN. In Verse, NaN equals itself. Bad values flow on silently.
**Do:** Guard results with `X.IsFinite[]`, which fails for infinity and NaN and otherwise gives `X` back.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/01_expressions.md, https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md
**API 44.10:** `IsFinite` and `Sqrt` found in `/Verse.org/Verse`; `Inf` and `NaN` are built-in words
**Label:** official, not tested by us

### [VERSE-016] Clamp, Min, Max, Sgn and Lerp are ready made
**Fact:** `Clamp(Val, A, B)` accepts its bounds in either order. `Min`, `Max`, `Sgn` and `Clamp` exist for `int` and `float`. `Log(B, X)` takes the base first.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md, Epic's Fortnite API files (44.10)
**API 44.10:** found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [VERSE-017] Trigonometry works in radians
**Fact:** `Sin`, `Cos`, `Tan` and their inverses use radians, and `PiFloat` is the nearest float to pi. `ArcSin` and `ArcCos` quietly clamp input outside -1 to 1.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md
**API 44.10:** found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [VERSE-018] Bit operations are functions, and shifts can fail
**Fact:** `BitAnd`, `BitOr`, `BitXor` and `BitNot` work on `int`. `BitShiftLeft[]` and `BitShiftRight[]` fail for a negative count. The book's version checks place the shifts, `ToBits` and `BitsToFloat` from 44.00.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/04_operators.md, https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md
**API 44.10:** not an API name (built into the compiler, so the API files do not list it)
**Label:** official, not tested by us

### [VERSE-019] A string is an array of bytes, not of letters
**Fact:** `string` is the same type as `[]char`, and a `char` is one UTF-8 byte. `"José".Length` is 5. A character outside ASCII in single quotes is a `char32`, a different type.
**Do:** Do not cut or count text by index when it can hold accents or emoji.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/01_expressions.md, https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-020] Braces in a string insert a value through ToString
**Fact:** `"Score: {Score}"` calls whichever `ToString` is in scope for that type. Defining `ToString(X:my_type):string` makes your own type usable in text. Write a literal brace as `\{`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md
**API 44.10:** `ToString` found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [VERSE-021] Join puts a separator between strings
**Fact:** `Join(Strings, Separator)` places the separator between elements only. A second version joins values of type `message`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md, Epic's Fortnite API files (44.10)
**API 44.10:** found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [VERSE-022] logic holds true or false and is tested with a question mark
**Fact:** `Flag?` succeeds when `Flag` is true. `logic{Expression[]}` turns success or failure into true or false.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/01_expressions.md, https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-023] Timers and clocks are part of the library (experimental)
**Fact:** `timer` counts from `StartSeconds` to `EndSeconds` against a `ReferenceClock`, such as `SecondsSinceEpochClock`. Counting down is the same with the higher number first, and `PlayRate` sets the speed.
**Do:** Check the experimental state of a feature before you plan to publish with it.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** `timer`, `clock` and `SecondsSinceEpochClock` found in `/Verse.org/Verse`
**Label:** official, not tested by us

## Containers

### [VERSE-024] An option holds one value or nothing
**Fact:** `?t` is an optional. `option{X}` fills it, `false` is the empty one, and `Maybe?` unwraps it or fails. `Maybe? or Default` gives a fallback, and `Maybe?.Field` reaches through it.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/03_containers.md, https://raw.githubusercontent.com/verselang/book/main/docs/08_failure.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-025] Arrays are values, and changing one makes a new array
**Fact:** Assigning an array copies it. `set A[0] = X` works on a `var` array and fails when the index does not exist. An array never grows by index.
**Do:** Append with `set A += array{X}`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/03_containers.md, https://raw.githubusercontent.com/verselang/book/main/docs/05_mutability.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-026] Array lookups and most array methods can fail
**Fact:** `A[I]`, `Find`, `Slice`, `Insert`, `Remove`, `RemoveElement`, `RemoveFirstElement`, `ReplaceElement`, `ReplaceFirstElement` and `Last` take square brackets. `RemoveAllElements`, `ReplaceAllElements` and `ReplaceAll` cannot fail. All of them return a new array.
**Do:** Store the result back into the variable; calling the method alone changes nothing.
Not compiled yet:
```verse
RemovePlayer(Players:[]agent, Target:agent):[]agent =
    if (Shorter := Players.RemoveFirstElement[Target]):
        Shorter
    else:
        Players
```
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/03_containers.md, Epic's Fortnite API files (44.10)
**API 44.10:** found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [VERSE-027] Last counts back from the end
**Fact:** `Values.Last[]` is the last element and `Values.Last[1]` the one before it. Both fail when there is no such element.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/03_containers.md
**API 44.10:** `Last` found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [VERSE-028] SortBy sorts an array with your own comparison
**Fact:** `SortBy(Array, Less)` returns a sorted copy. `Less` is a function that succeeds when its first argument should come first.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** found in `/UnrealEngine.com/Temporary`
**Label:** official, not tested by us

### [VERSE-029] Shuffle and the random functions live in the Random module
**Fact:** `Shuffle(Input)` returns a shuffled copy. `GetRandomInt(Low, High)` and `GetRandomFloat(Low, High)` give random numbers. All three have the `<transacts>` effect.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** found in `/Verse.org/Random`
**Label:** official, not tested by us

### [VERSE-030] A map looks a value up by key and remembers insertion order
**Fact:** `[key]value` maps fail on a missing key. `set M[K] = V` adds or replaces, while `set M[K] += 1` fails when the key is new. Two maps are equal only when their order matches too.
**Do:** Insert a first value before you count up.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/03_containers.md, https://raw.githubusercontent.com/verselang/book/main/docs/05_mutability.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-031] Removing a key means rebuilding the map
**Fact:** Released Verse has no direct delete for map keys. Loop over the map, skip the key, and assign the new map.
Not compiled yet:
```verse
WithoutKey(M:[string]int, Gone:string):[string]int =
    var Kept:[string]int = map{}
    for (Key -> Value : M, Key <> Gone):
        if (set Kept[Key] = Value) {}
    Kept
```
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/03_containers.md, https://raw.githubusercontent.com/verselang/book/main/docs/05_mutability.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-032] Not every type can be a map key
**Fact:** A key must be comparable. Classes and interfaces need `<unique>`. Arrays and maps are refused as keys even though they compare; `string` is the one exception.
**Do:** Use a tuple or struct for a compound key, such as grid coordinates.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/03_containers.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-033] A weak_map gives up counting and looping
**Fact:** `weak_map(key, value)` allows only one-entry reads and writes. It has no `Length`, cannot be looped over and cannot be compared.
**Do:** Keep a separate array of players when you need to visit every entry.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/03_containers.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-034] Tuples group a fixed number of mixed values
**Fact:** `(1, "two")` is read with round brackets, `Pair(0)`, and an index outside it is a compile error. A tuple turns into an array when its elements fit, never the other way. Single elements cannot be changed.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/03_containers.md, https://raw.githubusercontent.com/verselang/book/main/docs/05_mutability.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-035] Slice cuts out a part and leaves the end index out
**Fact:** `Values.Slice[1, 4]` gives the elements 1, 2 and 3, and `Values.Slice[2]` everything from 2 on. It fails for a negative or too large index, or when the start lies behind the end.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/03_containers.md, Epic's Fortnite API files (44.10)
**API 44.10:** `Slice` found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [VERSE-036] Concatenate joins a whole list of arrays
**Fact:** `Concatenate(Lists)` puts any number of arrays into one, while `+` joins two.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/03_containers.md, Epic's Fortnite API files (44.10)
**API 44.10:** `Concatenate` found in `/Verse.org/Verse`
**Label:** official, not tested by us

## Changing data

### [VERSE-037] Structs and collections copy, classes share
**Fact:** Assigning a struct, array, map or tuple makes an independent copy. Assigning a class instance shares the same object, so a change through one name shows through every other.
**Do:** Use a class for something with identity, such as a round or a player's state, and a struct for plain data.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/05_mutability.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-038] A class field changes only if the class declares it var
**Fact:** `var` on the variable lets you point it at another object. It never makes the object's own fields changeable; only `var` in the class does that.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/05_mutability.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-039] Struct fields can be set only when the struct is <computes>
**Fact:** `set S.Field = X` needs `S` to be a `var` and its struct type to be marked `<computes>`. Without the mark it is a compile error.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/05_mutability.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-040] The right side of set may not fail
**Fact:** `set Total = Values[0]` is a compile error, because the lookup can fail.
**Do:** Bind it first: `First := Values[0]`, then `set Total = First`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/05_mutability.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-041] set gives back the new value
**Fact:** An assignment is an expression whose value is what was stored. For `set N += 2` that is the updated `N`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/01_expressions.md, https://raw.githubusercontent.com/verselang/book/main/docs/05_mutability.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-042] An if picks a value, never a variable to write to
**Fact:** `set (if (Flag?) then A else B) = X` is a compile error. The same holds for `case`, `block` and `profile`.
**Do:** Put a `set` in each branch.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/07_control.md
**API 44.10:** not an API name
**Label:** official, not tested by us

## Failure and control flow

### [VERSE-043] Verse branches on success, not on true or false
**Fact:** An expression either succeeds with a value or fails with none. Array lookups, map lookups, comparisons, casts and calls to `<decides>` functions can fail. Failure is not an error and prints nothing.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/08_failure.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-044] Square brackets call something that may fail
**Fact:** `Function[]` is required for a `<decides>` function and `Function()` for one that always succeeds. The call must sit in a failure context: an `if` condition, a `for` clause, `not`, the left side of `or`, `option{}`, `logic{}`, or the body of a `<decides>` function.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/08_failure.md, https://raw.githubusercontent.com/verselang/book/main/docs/01_expressions.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-045] A failed context undoes its changes
**Fact:** Every `set` made inside a failure context is rolled back when that context fails, including changes made by the functions it called.
**Do:** Put a purchase in one `<transacts><decides>` function and check the result last.
Not compiled yet:
```verse
wallet := class:
    var Gold:int = 100
    Buy(Price:int)<transacts><decides>:void =
        set Gold -= Price
        Gold >= 0        # failing here restores Gold
```
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/08_failure.md, https://raw.githubusercontent.com/verselang/book/main/docs/00_overview.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-046] Testing for failure with not throws away the work
**Fact:** In `if (not DoWork[])`, a successful `DoWork` makes the condition fail, and its changes are rolled back.
**Do:** Write `if (DoWork[]) {} else { ... }`, or store `Done := logic{DoWork[]}` on its own line first.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/07_control.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-047] Names bound under not, and, or do not reach the body
**Fact:** In `if ((X := A[0]) and (Y := A[1]))` neither name is visible in the body. Names bound directly in the condition are visible in the `then` branch, never in `else`.
**Do:** Separate conditions with commas when you need their values.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/01_expressions.md, https://raw.githubusercontent.com/verselang/book/main/docs/07_control.md, https://raw.githubusercontent.com/verselang/book/main/docs/08_failure.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-048] An if condition must contain something that can fail
**Fact:** `if (1 + 1)` and an empty condition are compile errors.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/07_control.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-049] Casting is a failable call on the class name
**Fact:** `my_type[Value]` succeeds with the value as that type, or fails. The target can be any class that is not parametric.
**Do:** Use it to get from an `agent` to a `player`: `if (Player := player[Agent])`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/08_failure.md, https://dev.epicgames.com/documentation/fortnite/custom-round-logic-using-verse
**API 44.10:** `agent` and `player` found in `/Verse.org/Simulation`
**Label:** official, not tested by us

### [VERSE-050] case matches literals and enum values only
**Fact:** `case` works on `int`, `logic`, `char`, `string` and enums, not on `float`, objects or tuples. A pattern must be a literal or an enum value, never a named constant.
**Do:** Compare with `if` for named values.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/01_expressions.md, https://raw.githubusercontent.com/verselang/book/main/docs/07_control.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-051] An open enum always needs a fallback in case
**Fact:** A closed enum is checked for missing values. An open one can gain values later, so its `case` needs a `_` branch or a `<decides>` function around it.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/07_control.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-052] for returns an array and skips what fails
**Fact:** `for (Item : Items, Item.Ready?)` runs its body only when every clause succeeds and collects the results in an array. Several sources in one `for` give every combination. `Index -> Item` gives the index or key too.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/07_control.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-053] Ranges include both ends and live only inside for
**Fact:** `0..4` gives five numbers, and `5..1` gives none. A range cannot be stored or passed on.
**Do:** Loop over an array by index with `0..Items.Length - 1`, or better, use `Index -> Item : Items`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/07_control.md, https://raw.githubusercontent.com/verselang/book/main/docs/01_expressions.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-054] break leaves loop only, and there is no continue
**Fact:** `break` in a `for` is an error, unless the `for` sits inside a `loop`, and then it leaves that `loop`.
**Do:** Filter in the `for` clause instead of skipping, and use `first` when you want only the first match.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/07_control.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-055] first stops at the first match and fails when there is none
**Fact:** `first (P : Players, IsReady[P]). P` gives the value of its body for the first iteration that succeeds. With no match it fails, so it belongs in an `if`, an `option{}` or before `or`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/07_control.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-056] A decides function cannot return early
**Fact:** Its whole body is a failure context, and `return` may not leave one. `return` is accepted only as the final expression, or in every branch of a final `if`.
**Do:** Move the remaining work into an `else` branch.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/07_control.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-057] defer runs clean-up when its scope ends
**Fact:** A `defer:` block runs when the scope around it ends, also on `return`, `break` and when a concurrent task is cancelled. Several run in reverse order. It does not run when the scope fails and is rolled back.
**Do:** Use it to give back what a task took. It may not fail, suspend, `return` or `break`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/07_control.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-058] A runtime error is not a failure and cannot be caught
**Fact:** `Err("...")`, a stack overflow from deep recursion and a bad number conversion raise runtime errors. They pass straight through `if` and `or`.
**Do:** Rule these cases out beforehand, and prefer `loop` or `for` over deep recursion.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/08_failure.md
**API 44.10:** `Err` found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [VERSE-059] first counts as something that can fail, always
**Fact:** Since 44.00 even `first{X : Values}` with nothing but a generator can fail, so it is refused on the right side of `set` and as a map key (error 3502).
**Do:** Store it first: `Value := first{X : Values}` in a failure context, then use `Value`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-060] Comparing an optional with a plain value never succeeds
**Fact:** `Maybe = 42` compiles when `Maybe` is an `?int`, but it always fails.
**Do:** Unwrap it first: `Maybe? = 42`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/08_failure.md
**API 44.10:** not an API name
**Label:** official, not tested by us

## Functions

### [VERSE-061] A function must state its result type
**Fact:** `Answer() := 42` is an error; write `Answer():int = 42`. A function with nothing to give back returns `void`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/06_functions.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-062] Named arguments use a question mark on both sides
**Fact:** `Log(Text:string, ?Level:int = 1)` is called as `Log("Hi", ?Level := 2)`. Named parameters come after the positional ones and may be left out only when they have a default.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/06_functions.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-063] A single tuple can stand in for the arguments
**Fact:** A tuple whose elements match is spread over the parameters. A tuple held in a variable cannot be combined with named arguments.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/06_functions.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-064] Extension methods add a call to an existing type
**Fact:** `(N:int).Double():int = N * 2` allows `5.Double()`. They cannot be passed around as values and may not repeat a method the class already has. They are visible only where their module is.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/06_functions.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-065] Functions can be stored and passed, but lambdas do not exist
**Fact:** A function type is written `type{_(:int):int}`, with its effects. The `=>` form for unnamed functions is not supported.
**Do:** Pass a named function or a method. For an event handler that needs extra data, use a method on a small class that holds that data.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/06_functions.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-066] A function with fewer effects fits where more are allowed
**Fact:** A `<computes>` function can be passed where a `<transacts>` one is expected, never the reverse.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/06_functions.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-067] Overloads need parameter types that cannot overlap
**Fact:** Two functions may share a name only when no value fits both. These pairs clash: a class and its subclass, a class and any interface, `[]t` and `[k]t`, `?t` and `logic`, and `void` with anything. Different effects or result types do not help.
**Do:** Give the functions different names when in doubt.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/06_functions.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-068] Generic functions declare their types with where
**Fact:** `First(Items:[]t where t:type)<decides>:t = Items[0]` works for any element type. `where t:subtype(comparable)` allows `=`, and `where t:subtype(my_class)` allows that class's members.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/06_functions.md, https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-069] Compiler-made functions cannot be used as values
**Fact:** Built-in functions such as `Abs` can be called but not stored or passed.
**Do:** Wrap one in your own function first.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md
**API 44.10:** not an API name (built into the compiler, so the API files do not list it)
**Label:** official, not tested by us

### [VERSE-070] Only five operators can be given a meaning for your types
**Fact:** `+`, `-`, `*`, `/` and the minus sign in front can be defined, as in `operator'+'(A:vec, B:vec):vec`. They must be free functions, not methods. `set X += Y` does not follow from a defined `+`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/04_operators.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-071] Arguments run in the order you write them
**Fact:** The object before the dot is read first, then arguments from left to right, then defaults.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/06_functions.md
**API 44.10:** not an API name
**Label:** official, not tested by us

## Structs and enums

### [VERSE-072] A struct is plain data without methods
**Fact:** Struct fields are public, there are no methods and no inheritance, and assigning one copies it. Two structs are equal when all fields are equal, provided every field can be compared.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/09_structs_enums.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-073] Enums belong at module or class level
**Fact:** An `enum` cannot be defined inside a function or used inside an expression. Values are written `my_enum.Value`, and values of two different enums are never equal.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/09_structs_enums.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-074] A closed enum is fixed once published, an open one can grow
**Fact:** Enums are `<closed>` unless marked `<open>`. Only an `<open>` enum may gain values after publishing, and every `case` over it needs a `_` branch or a `<decides>` function.
**Do:** Mark an enum `<open>` before the first publish when its list will grow, such as item types.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/09_structs_enums.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-075] Unreachable case branches are reported
**Fact:** A repeated value, or a value after `_`, is an error. A `_` after every value of a closed enum gives only a warning. `@ignore_unreachable` in front of a branch silences it.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/09_structs_enums.md
**API 44.10:** not an API name (built into the language)
**Label:** official, not tested by us

### [VERSE-076] An enum value may need its own qualifier
**Fact:** When a value's name already exists outside the enum, or is a reserved word, write it as `(my_enum:)Start` in the definition.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/09_structs_enums.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-077] Maps can be edited in the Details panel
**Fact:** Since 44.00 `@editable` is allowed on maps. It is not allowed on a field whose type is a type variable of a generic class.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** `editable` found in `/Verse.org/Simulation`
**Label:** official, not tested by us

## Classes and interfaces

### [VERSE-078] Classes are defined at module level only
**Fact:** A class cannot be written inside another class, a struct, an interface or a function.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-079] Objects are made by naming the fields
**Fact:** `my_class{Field := Value}` builds an object. Fields with a default may be left out; the others must be given.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-080] A field default cannot call an ordinary function
**Fact:** The compiler refuses calls in a field's default value with "divergent calls cannot define data-members".
**Do:** Give the field a simple default and do the work in a `block:` in the class, or in a constructor function.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md, https://raw.githubusercontent.com/verselang/book/main/docs/13_effects.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-081] A block in a class runs each time an object is made
**Fact:** It sees `Self` and every field, with the values this object received. It may not fail or suspend, and everything it calls must be `<transacts>` or narrower.
**Do:** Do not rely on whether the parent's or the child's block runs first; the book says the two runtimes differ.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-082] A constructor function builds an object in one call
**Fact:** Mark it `<constructor>` and leave out the return type. It may be `<decides>` to refuse bad input, but not `<suspends>`. Call it by its plain name.
Not compiled yet:
```verse
item := class:
    Name:string
    Price:int
MakeItem<constructor>(InName:string, InPrice:int)<transacts><decides> := item:
    Name := InName
    Price := block:
        InPrice >= 0    # no item is made when this fails
        InPrice
```
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-083] A constructor can hand over to one other constructor
**Fact:** Inside the braces of an object, `MakeBase<constructor>(...)` fills the parent's fields. Only one such call is allowed, and it must build the same class or its direct parent. When it builds the same class, fields set before it are ignored.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-084] A class has one parent class and any number of interfaces
**Fact:** A child cannot redefine a field it can see in the parent. A method is replaced with `<override>`, with the same parameters and no wider effects. Its result may be a subtype.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-085] super with a colon calls the parent's version
**Fact:** `(super:)Method()` runs the parent's method on the same object. `super{}` builds a new parent object, which is rarely what you want.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-086] The object's real type decides which override runs
**Fact:** A call through a parent-typed variable, or from inside a parent method, still reaches the child's override.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

## Effects

### [VERSE-087] A function without effect marks may do everything except fail or wait
**Fact:** No specifier means it may read, write and create, and it carries the internal `no_rollback` effect, so a failure context refuses it.
**Do:** Mark every function that you want to call inside `if` or from a `<decides>` function as `<transacts>` or narrower.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/13_effects.md, https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-088] The heap effects go from <computes> to <transacts>
**Fact:** `<computes>` touches no changeable data, `<reads>` may look at it, `<writes>` may change it, `<allocates>` may create it. `<transacts>` covers all three. A plain `set` needs `<transacts>`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/13_effects.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-089] A function cannot both fail and wait
**Fact:** `<decides>` and `<suspends>` cannot be combined on one function.
**Do:** Let a `<suspends>` function return an option or a `logic`, and test that value on the next line.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/13_effects.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-090] Suspending calls do not belong in an if condition
**Fact:** `if (X := WaitForIt()?)` is an error when `WaitForIt` is `<suspends>`.
**Do:** Write `Answer := WaitForIt()` first, then `if (X := Answer?)`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/13_effects.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-091] Classes, structs and interfaces can carry an effect too
**Fact:** It limits what making one may do. A `<computes>` class cannot run a `block` that writes, and a class must allow at least the effects of the interfaces it uses. `<suspends>` and `<decides>` are not allowed there.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/13_effects.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-092] Later versions may do less, never more
**Fact:** For published code, removing an effect from a public function is compatible and adding one is not.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/13_effects.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-093] A type written after a colon may not run an ordinary function
**Fact:** From 44.10 a function such as `Key(t:type)<computes>:type = t` can no longer be used where a type is expected.
**Do:** Write it as a type alias without a result type: `key(t:type) := t`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/13_effects.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-094] <predicts> lets a member function run on the player's device at once
**Fact:** New in 44.10. Without it all island Verse code runs on the server and players wait for the round trip. A member function marked `<predicts>` runs on the device immediately, the server runs it too, and the engine corrects the player's view when the results differ.
**Do:** Use it for doors, sounds and movement that should react at once. Rely on the release note here: the language book still calls this effect unreleased.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10), https://raw.githubusercontent.com/verselang/book/main/docs/13_effects.md
**API 44.10:** not an API name (built into the language); many functions in `/Verse.org/Verse` and `/Verse.org/SpatialMath` carry the mark
**Label:** official, not tested by us

### [VERSE-095] Keep fair-play rules on the server with a dictate block
**Fact:** Inside a `<predicts>` function, code in a `dictate:` block stays on the server. Everything else that the function calls must be able to predict too.
**Do:** Put rewards, damage and eliminations in `dictate:`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10), https://raw.githubusercontent.com/verselang/book/main/docs/13_effects.md
**API 44.10:** not an API name
**Label:** official, not tested by us

## Class details

### [VERSE-096] A class instance can be compared only when its class is <unique>
**Fact:** `<unique>` gives each object an identity, so `=` and `<>` work and the object can be a map key. One `<unique>` interface in the family is enough. Without it, comparing two objects is an error.
**Do:** Mark classes for players' state, enemies or handles `<unique>` when you need to find them again.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-097] <concrete> promises that a class can be made empty
**Fact:** Every field, inherited ones included, needs a default, so `my_class{}` works. A child class is not held to it unless it carries the mark too. `<concrete>` and `<abstract>` exclude each other.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-098] <abstract> classes exist only to be inherited from
**Fact:** They cannot be made directly, and their methods may have no body. Every normal child must supply those methods.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-099] <final> belongs after the word class
**Fact:** `my_type := class<final>{}` stops inheritance. Since 42.40, `my_type<final> := class{}` is an error. On a method `<final>` stops overriding, and on a field it locks the default.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-100] A default may read an earlier <final> field
**Fact:** A field default cannot read other fields, except a `<final>` field with a default that stands earlier in the same class. Structs do not allow it at all.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-101] Casting to a generic class is refused
**Fact:** `container(int)[Value]` is an error, because the type argument no longer exists when the game runs. A plain class that inherits from `container(int)` can be a target.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-102] Pass a type to test against as castable_subtype
**Fact:** A parameter of type `castable_subtype(base)` accepts a class, and `Kind[Item]` tests an object against it. In 44.10, keep `<castable>` on the base class; from 45.00 any class that is not generic qualifies.
**Do:** Keep the type in a field or function parameter. The book warns that casting through a class's own type parameter can stop the program.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** `castable_subtype` found in `/Verse.org/Verse`; it is part of the language
**Label:** official, not tested by us

### [VERSE-103] A private field needs a default
**Fact:** A field that is `<private>` or `<protected>` and has no default makes the class impossible to build from outside, so the compiler refuses it.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-104] Interfaces can hold fields and finished methods
**Fact:** An interface may declare fields, also `var` ones, and methods with a body. A class replaces them with `<override>`, on fields as well. An interface cannot give an inherited field a new default.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-105] A generic interface cannot have a var field
**Fact:** The compiler answers "mutable members in parametric interfaces are not yet implemented".
**Do:** Put the changing field in the class that uses the interface.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-106] Generic classes take their type in round brackets
**Fact:** `box(t:type) := class: Value:t` is used as `box(int){Value := 1}`. The same type argument always gives the same type. A generic type may refer to itself only with the same type argument, and only from inside a class.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-107] A function cannot infer the type of a generic class that has a var of that type
**Fact:** `Reset(C:cell(t) where t:type)` is refused when `cell` has `var Value:t`.
**Do:** Pass the type as the first parameter: `Reset(t:type, C:cell(t), New:t)`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-108] <final_super> keeps a class directly under its base
**Fact:** A class marked `<final_super>` sits directly below a base marked `<final_super_base>`, and can itself be inherited from. Scene Graph components use this.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** `final_super` found in `/Verse.org/SceneGraph`
**Label:** official, not tested by us

## Naming clashes

### [VERSE-109] A name may exist only once along a path of scopes
**Fact:** A class method cannot have the name of a function in the module around it, a local cannot have the name of a field, and a function cannot be called the same as a module. The order in the file makes no difference.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-110] A qualifier lets two things share a name
**Fact:** Define the member as `(my_class:)Update()` and it no longer clashes with `Update` outside. When two members of one object share a name, every call needs the qualifier, as in `Thing.(my_class:)Update()`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-111] Two interfaces may offer the same method name
**Fact:** The class overrides each one separately, and callers say which one they mean.
Not compiled yet:
```verse
walker := interface:
    Speed():float
swimmer := interface:
    Speed():float
frog := class(walker, swimmer):
    (walker:)Speed<override>():float = 1.0
    (swimmer:)Speed<override>():float = 3.0
```
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-112] A module or folder called UI can clash with Epic's new one
**Fact:** The release note says that `/Verse.org/SceneGraph` contains a module `UI` since 44.00, still without features. A project with its own `UI` module or folder then gets error 3588, "Ambiguous identifier". Importing `/Fortnite.com/UI` can clash in the same way with anything named `Map` or `UI`.
**Do:** Write the full path of your module as qualifier, `(/YourPath/YourProject:)UI.MyIcon`, or pick another folder name in new projects.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name; the API files list the modules `/Fortnite.com/UI` and `/Fortnite.com/UI/Map`, but no `UI` under `/Verse.org/SceneGraph`
**Label:** official, not tested by us

### [VERSE-113] Your own Subscribe on events can clash with the built-in one
**Fact:** `event(t)` gained `Subscribe` in 43.00. An extension method of the same name in your code then gives an ambiguity error.
**Do:** Delete your own version and use the built-in one, which returns a `cancelable`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-40-fortnite-ecosystem-updates-and-release-notes (42.40), https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** `event`, `subscribable` and `cancelable` found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [VERSE-114] Import the new spatial math, and not next to the old one
**Fact:** `/Verse.org/SpatialMath` replaces `/UnrealEngine.com/Temporary/SpatialMath`, which is to be deprecated in 45.00. The axes are now `Forward`, `Left` and `Up` instead of `X`, `Y`, `Z`. `vector2` and `vector2i` live in `/UnrealEngine.com/Temporary/UI`, and importing that next to the old module makes calls such as `Distance` ambiguous.
**Do:** Change one file at a time. Turn the sign of `Left` around for positions and directions, but not for scales.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** `vector3` found in `/Verse.org/SpatialMath`; `vector2` and `vector2i` found in `/UnrealEngine.com/Temporary/UI`
**Label:** official, not tested by us

### [VERSE-115] Do not import a whole company path
**Fact:** `using { /UnrealEngine.com }` brings in every module name below it, so a new one such as `Marketplace` can clash with yours.
**Do:** Import only the modules you use.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Modules and names

### [VERSE-116] Members of a <scoped> interface must be public or protected to be used by its target
**Fact:** An `internal` member of an interface with `<scoped{...}>` can no longer be reached in the module it is scoped to. Before 42.00 that compiled.
**Do:** Mark such members `<public>` or `<protected>`.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-00-fortnite-ecosystem-updates-and-release-notes (42.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-117] Every folder is a module
**Fact:** A folder in the Verse project is a module with the folder's name. All `.verse` files in it share one set of names and see each other without `using`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/16_modules.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-118] using brings one module into one file
**Fact:** Write one `using { /Path }` line per module, at the top of the file or directly inside a `module:` body. It counts for that file only, so each file needs its own lines. Paths are case-sensitive.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/16_modules.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-119] Import the parent module before its child
**Fact:** `using { Inventory }` works only after `using { GameSystems }` when `Inventory` lives inside `GameSystems`. `using { GameSystems.Inventory }` does it in one line.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/16_modules.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-120] import gives a module a short name
**Fact:** `Rand := import(/Verse.org/Random)` lets you write `Rand.GetRandomInt(1, 6)`. The alias works in every file of the same module, may only stand at module level, and takes a path, not a string.
**Do:** Use it when two modules share names.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/16_modules.md
**API 44.10:** `GetRandomInt` found in `/Verse.org/Random`
**Label:** official, not tested by us

### [VERSE-121] Members of a module are internal unless you say public
**Fact:** Without a specifier a definition is seen only inside its own module. To reach a nested module from outside, every module on the way must be accessible too.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/16_modules.md, https://raw.githubusercontent.com/verselang/book/main/docs/12_access.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-122] Module-level values need a written type
**Fact:** `Limit:int = 100` is allowed at module level and `Limit := 100` is an error. Only definitions may stand there, no loose statements.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/16_modules.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-123] A plain var is not allowed at module level
**Fact:** Changing data at module level must be a `weak_map` keyed by `session` or `player`. Keys such as `int`, `string` or a struct are refused.
**Do:** Use `session` for data of the running session and `player` for saved data.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/16_modules.md, https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse
**API 44.10:** `session` and `player` found in `/Verse.org/Simulation`
**Label:** official, not tested by us

### [VERSE-124] Let other modules read a module variable but not write it
**Fact:** The level after `var` says who may write, the one after the name who may read: `var<internal> Points<public>:weak_map(session, int) = map{}`. `<private>` and `<protected>` are errors here.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/16_modules.md
**API 44.10:** `session` found in `/Verse.org/Simulation`
**Label:** official, not tested by us

### [VERSE-125] The same name in two imported modules must be qualified
**Fact:** The compiler reports an ambiguous name and does not guess. Name the source with dot notation (`melee.Bonus`) or with a path qualifier (`(/X:)Bonus`).
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/16_modules.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-126] (local:) keeps your own name when a module adds the same one
**Fact:** A new public name in an imported module can clash with a parameter or local of yours. `(local:)Value` always means the local one, and works on parameters, locals, loop variables and class blocks.
**Do:** Fix clashes after an update by renaming or with a qualifier.
Not compiled yet:
```verse
mixer := module:
    Volume<public>:int = 5
    Mix<public>((local:)Volume:int)<computes>:int =
        (mixer:)Volume + (local:)Volume
```
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/16_modules.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-127] A nested name may not repeat an outer one
**Fact:** Verse refuses shadowing. Even with `(local:)`, an inner block cannot redefine a local of the same function.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/16_modules.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-128] Using works on one object too
**Fact:** Inside a function, `using{Settings}` lets you write `Volume` for `Settings.Volume` until the block ends. It needs a plain name that is not a `var`. Names that two such objects share must be written in full.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/16_modules.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-129] Two modules cannot import each other
**Fact:** Move the shared part to a third module, or put interfaces in a module of their own.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/16_modules.md
**API 44.10:** not an API name
**Label:** official, not tested by us

## Changing published code

### [VERSE-130] Public names in published code are permanent
**Fact:** A published public definition cannot be removed, renamed or turned into another kind of thing. Giving it more access later is allowed, giving it less is not.
**Do:** Keep things `<internal>` until somebody else must use them.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/18_evolution.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-131] A published class can be opened but not closed
**Fact:** `<final>` may be removed later, `<unique>` may be added and `<abstract>` may be removed. The opposite steps are errors. New fields need a default, and fields cannot be removed.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/18_evolution.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-132] The body of a public function without <reads> is fixed
**Fact:** The compiler takes such a function as a promise of the same answer for the same input, so its code may not change after publishing.
**Do:** Give a public function `<reads>` or `<transacts>` when its rules may still change.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/18_evolution.md
**API 44.10:** not an API name
**Label:** official, not tested by us

## Types

### [VERSE-133] void takes anything, any forgets what it was
**Fact:** A `void` result discards the value. A value typed `any` keeps its data but loses its type, so it cannot be compared or used as a map key. Mixed `if` branches quietly turn into `any`.
**Do:** Use a generic `t` with `where t:type` when the caller must get the same type back.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/11_types.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-134] A type alias is only another name
**Fact:** `player_id := int` creates no new type, so any `int` still fits. Aliases live at module level, may be used before they are written, and cannot be more public than the type they name.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/11_types.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-135] A refined number type rejects values out of range
**Fact:** `percent := type{_X:float where 0.0 <= _X, _X <= 1.0}` allows only that range. `percent[Value]` checks a number while the game runs and fails outside it.
**Do:** The bounds must be plain numbers, with a decimal point for `float`. Names, calls, `=` and `<>` are not allowed.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/11_types.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-136] A where type cannot be cast to or built from
**Fact:** A type variable from a `where` clause is worked out by the compiler and does not exist when the game runs.
**Do:** Take the type as a normal parameter, `Kind:castable_subtype(base)`, when you need it for a cast.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/11_types.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-137] concrete_subtype lets you make objects from a stored type
**Fact:** With `Kind:concrete_subtype(base)`, `Kind{}` builds the object from its defaults. Fields cannot be set in those braces.
**Do:** Give every field a default and leave the class non-abstract. 44.10 does not yet check this; from 45.00 a wrong type is an error.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/11_types.md
**API 44.10:** not an API name (built into the language)
**Label:** official, not tested by us

### [VERSE-138] One type variable takes one limit
**Fact:** Writing two `where` limits for the same `t` is not supported yet.
**Do:** Make one interface that combines both and use that as the limit.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/11_types.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-139] A classifiable_subset tracks which kinds of objects are present
**Fact:** `MakeClassifiableSubset(Items)` makes a fixed set. `Contains[kind]` succeeds when an object of that class or a child class is in it. `ContainsAll`, `ContainsAny` and `FilterByType` work the same way.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/11_types.md, Epic's Fortnite API files (44.10)
**API 44.10:** found in `/Verse.org/Verse`
**Label:** official, not tested by us

## Access

### [VERSE-140] Everything is <internal> until you say otherwise
**Fact:** `<internal>` means visible in the same module. `<public>` is visible everywhere, `<protected>` in the class and its children, `<private>` only in the class itself.
**Do:** Start narrow. A published `<public>` name is a promise that is hard to take back.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/12_access.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-141] Reading and writing can have different access
**Fact:** `var<private> Score<public>:int = 0` lets everyone read and only the class write.
**Do:** Prefer this to a getter method.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/12_access.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-142] A definition cannot be more public than the types it shows
**Fact:** A `<public>` function with an `<internal>` class in its signature is an error. From 44.30 this also covers generic types such as `box(int)`.
**Do:** Fix the generic cases now, before the upgrade.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/12_access.md, https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-143] scoped shares a name with chosen modules only
**Fact:** `<scoped{ModuleA, ModuleB}>` opens a definition to those modules. Its members stay `<internal>` until they are marked too.
**Do:** Check the spelling of a full path inside `scoped`; a wrong path gives no error and grants nothing.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/12_access.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-144] Specifiers on the name and on class mean different things
**Fact:** `shop<public> := class<internal>` lets anyone name the class but only the module build it. Kinds such as `<final>`, `<unique>` and `<concrete>` belong after `class`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/12_access.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-145] Some annotations are for Epic only
**Fact:** `@deprecated`, `@experimental`, custom attributes, and fields with `<getter(...)>` and `<setter(...)>` are internal features that island code cannot use. Code that uses an API marked experimental cannot be published.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/12_access.md
**API 44.10:** not an API name (built into the language)
**Label:** official, not tested by us

## Player-facing text

### [VERSE-146] Text shown to players is a message, defined with <localizes>
**Fact:** `Welcome<localizes>:message = "Welcome!"` can be translated. It must stand at module or class level, state the type `message`, and be a plain string.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/12_access.md
**API 44.10:** `message` found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [VERSE-147] Messages take a small set of parameter types
**Fact:** `string`, `int`, `float`, `message`, and in Fortnite `agent` and `player`, which show the player's name. An `int` is shown with thousands separators. Any other name in braces is printed as it stands.
Not compiled yet:
```verse
HitText<localizes>(Who:agent, Points:int):message = "{Who} scored {Points}"
```
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/12_access.md
**API 44.10:** `message` found in `/Verse.org/Verse`; `agent` found in `/Verse.org/Simulation`
**Label:** official, not tested by us

### [VERSE-148] Build lists of text with Join, not by gluing strings
**Fact:** `Join(Messages, Separator)` returns one `message` that can still be translated. `Localize(Message)` turns it into a `string`.
**Do:** Write whole sentences with parameters, so translators can change the word order.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/12_access.md
**API 44.10:** `Join` and `Localize` found in `/Verse.org/Verse`
**Label:** official, not tested by us

## Concurrency

### [VERSE-149] Only <suspends> functions can wait
**Fact:** `Sleep`, `Await` and the concurrency blocks need a `<suspends>` function around them. Every caller must be `<suspends>` too, except where the call is wrapped in `spawn`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md, https://raw.githubusercontent.com/verselang/book/main/docs/13_effects.md
**API 44.10:** `Sleep` found in `/Verse.org/Simulation`
**Label:** official, not tested by us

### [VERSE-150] sync runs parts side by side and waits for all of them
**Fact:** It returns a tuple with the results in written order. At least two parts must be able to wait. When they take different times, the slowest one decides when it ends.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-151] race keeps the first to finish and cancels the rest
**Fact:** Its value is the winner's value. Parts start in order, and when one finishes without waiting, the parts after it never start.
**Do:** Use it for time limits.
Not compiled yet:
```verse
WaitOrTimeout(Ready:awaitable(int))<suspends>:?int =
    race:
        block:
            Value := Ready.Await()
            option{Value}
        block:
            Sleep(5.0)
            false
```
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md
**API 44.10:** `awaitable` found in `/Verse.org/Concurrency`; `Sleep` found in `/Verse.org/Simulation`
**Label:** official, not tested by us

### [VERSE-152] rush continues after the first finisher but lets the others run
**Fact:** The rest keep running until they finish or the surrounding function ends. `rush` cannot stand directly inside `loop` or `for`; wrap it in a function.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-153] branch starts work that ends with the function around it
**Fact:** The body starts at once and the code goes on without waiting. It is cancelled when the function returns.
**Do:** Do not use it for work that must finish, such as saving. The book notes that the older runtime refuses `branch` directly in a loop, so put it in its own function there.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-154] spawn starts work that outlives its caller
**Fact:** `spawn{Function()}` works in any function and takes exactly one call to a `<suspends>` function. It returns a `task(t)`, and `Await()` on it gives the result, as often as you ask.
**Do:** Give every spawned loop a clear way to end, because nothing stops it for you.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md
**API 44.10:** `task` found in `/Verse.org/Concurrency`
**Label:** official, not tested by us

### [VERSE-155] Stop background work with a race against an event
**Fact:** A `task` offers no cancel call to creators in 44.10. Work that stands in a `race` next to an event's `Await()` ends when the event is signalled.
**Do:** Keep the event where the code that wants to stop the work can signal it.
Not compiled yet:
```verse
RunUntil(Stop:awaitable(int))<suspends>:void =
    race:
        Stop.Await()
        loop:
            Print("Working")
            Sleep(1.0)
```
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md
**API 44.10:** `task` and `awaitable` found in `/Verse.org/Concurrency`
**Label:** official, not tested by us

### [VERSE-156] Cancelling takes effect only where code waits
**Fact:** Code between two waits always runs to the next wait. Then `defer` blocks run and the work stops.
**Do:** Put `Sleep(0.0)` in long loops.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md
**API 44.10:** `Sleep` found in `/Verse.org/Simulation`
**Label:** official, not tested by us

### [VERSE-157] A loop that never waits freezes the update and ends in an error
**Fact:** A `loop` without `Sleep`, `Await` or `break` compiles, then fails with a runtime error in play.
**Do:** Give every endless loop a wait on every path through it.
**Source:** https://dev.epicgames.com/documentation/fortnite/debugging-and-troubleshooting-in-verse, https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md
**API 44.10:** `Sleep` found in `/Verse.org/Simulation`; `awaitable`, which has `Await`, found in `/Verse.org/Concurrency`
**Label:** official, not tested by us

### [VERSE-158] Sleep(0.0) gives other work a turn
**Fact:** It is the smallest wait and serves as a cancel point. The book says it may continue in the same update when nothing else is pending.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md
**API 44.10:** `Sleep` found in `/Verse.org/Simulation`
**Label:** official, not tested by us

### [VERSE-159] Names made inside one part stay there
**Fact:** A name defined in a part of `sync`, `race` or `rush` is unknown outside it. Take results from the value of the whole block.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-160] return inside a sync or race part leaves the whole function
**Fact:** It drops the other parts too. A `return` inside a function called by the part only leaves that function. In `spawn`, `branch` and `defer`, `return` is an error.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md
**API 44.10:** not an API name
**Label:** official, not tested by us

### [VERSE-161] An event reaches only those already waiting
**Fact:** `event(t)` wakes every task that is waiting in `Await()` and gives each the same value. A `Signal` with nobody waiting is lost.
**Do:** Start the waiting side first, and keep the last value in a variable when late readers need it.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md
**API 44.10:** `event` found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [VERSE-162] Your own events can also be subscribed to
**Fact:** Since 43.00, `event(t)` has `Subscribe(Handler)`. The handler runs inside each `Signal`, may not wait, and stays until you call `Cancel()` on the returned `cancelable`. Subscribing twice means two calls.
**Do:** Subscribe when no signal may be missed. Do not rely on the order of handlers.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md, Epic's Fortnite API files (44.10)
**API 44.10:** `event`, `subscribable` and `cancelable` found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [VERSE-163] Hand out an event so others can listen but not signal
**Fact:** `listenable(t)` offers `Await` and `Subscribe` only. `MakeProxyListenable(Event)` returns a separate object that has no `Signal` at all.
**Do:** Keep the event `<private><final>` and publish the proxy.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md
**API 44.10:** `listenable` and `MakeProxyListenable` found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [VERSE-164] Subscribing inside a failed context is undone
**Fact:** `Subscribe` and `Cancel` on an event follow the same rollback as `set`.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md
**API 44.10:** `event`, `Subscribe` and `Cancel` found in `/Verse.org/Verse`
**Label:** official, not tested by us

### [VERSE-165] The epoch clock stands still inside one transaction
**Fact:** `GetSecondsSinceEpoch()` returns real-world seconds as a `float` and gives the same value for the whole transaction. It cannot time a piece of code.
**Do:** Use `profile` for timing, and `GetSimulationElapsedTime()` for game time.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md, Epic's Fortnite API files (44.10)
**API 44.10:** `GetSecondsSinceEpoch` found in `/Verse.org/Verse`; `GetSimulationElapsedTime` found in `/Verse.org/Simulation`
**Label:** official, not tested by us

## Not in Fortnite yet

### [VERSE-166] Live variables and reactive blocks
**Fact:** The book describes `live`, `await{}`, `upon`, `when` and `batch`, which follow changes to variables by themselves. The chapter is marked unreleased, and the compiler reports these words as unknown names.
**Do:** Use `event(t)` with `Await` or `Subscribe`, and signal it in the function that changes the value.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/15_live_variables.md
**API 44.10:** `event` found in `/Verse.org/Verse`; the five words are NOT FOUND
**Label:** official, not tested by us

### [VERSE-167] Unions
**Fact:** Types of the form "one of these variants, each with its own data" are described in the book and marked unreleased.
**Do:** Use an enum plus optional fields, or a small family of classes.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/09_structs_enums.md
**API 44.10:** NOT FOUND
**Label:** official, not tested by us

### [VERSE-168] Functions inside functions
**Fact:** The book describes nested functions, and the short form with `=>`, but marks them as not available.
**Do:** Use a method or a function at module level.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/06_functions.md
**API 44.10:** NOT FOUND
**Label:** official, not tested by us

### [VERSE-169] Deleting a map entry with set
**Fact:** `set Scores[Key] : false` is described for a later version.
**Do:** Build a new map without the entry.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/03_containers.md
**API 44.10:** NOT FOUND
**Label:** official, not tested by us

### [VERSE-170] Conversions between characters and code numbers
**Fact:** `ToCodeUnit`, `ToCodePoint`, `ToChar[]`, `ToChar32[]` and `ToChars` are tied to 45.00.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/02_primitives.md
**API 44.10:** `ToCodeUnit` and `ToChar32` NOT FOUND
**Label:** official, not tested by us

### [VERSE-171] Cancelling a task from outside, and asking for its state
**Fact:** `Cancel()` and tests such as `Active[]` on a `task` are closed to creators.
**Do:** See the entry on `race` with a stop event.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md
**API 44.10:** `Cancel` on `task` NOT FOUND
**Label:** official, not tested by us

### [VERSE-172] NextTick and sticky_event
**Fact:** `NextTick()` would wait exactly one update, and `sticky_event` would remember its last signal.
**Do:** Use `Sleep(0.0)`, and keep the last value in a variable.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/14_concurrency.md
**API 44.10:** `NextTick` and `sticky_event` NOT FOUND
**Label:** official, not tested by us

### [VERSE-173] ArraySync
**Fact:** The debugging page recommends `ArraySync()` to wait for one task per array element.
**Do:** Spawn the tasks, keep them in an array and `Await()` each one in turn.
**Source:** https://dev.epicgames.com/documentation/fortnite/debugging-and-troubleshooting-in-verse
**API 44.10:** `ArraySync` NOT FOUND
**Label:** official, not tested by us

### [VERSE-174] Finding the class directly under a base
**Fact:** `GetCastableFinalSuperClass` is described in the book.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/10_classes_interfaces.md
**API 44.10:** `GetCastableFinalSuperClass` NOT FOUND
**Label:** official, not tested by us

### [VERSE-175] Saving through JSON by hand
**Fact:** `Persistence.ToJson[]` and `Persistence.FromJson[]` are marked unreleased. Normal saving through `weak_map(player, t)` does not need them.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/17_persistable.md
**API 44.10:** `ToJson` and `FromJson` NOT FOUND
**Label:** official, not tested by us

### [VERSE-176] Saved classes with a parent
**Fact:** From 45.00 a `<persistable>` class may inherit from another one in the same project. Once published, that family can no longer change its parents.
**Do:** In 44.10 write `<final><persistable>` without a parent. A final class may be opened later.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/17_persistable.md, https://raw.githubusercontent.com/verselang/book/main/docs/18_evolution.md
**API 44.10:** NOT FOUND
**Label:** official, not tested by us

### [VERSE-177] Marking your own code as deprecated or experimental
**Fact:** `@deprecated` and `@experimental` exist, but only Epic's own code can use them.
**Do:** Write a comment and keep the old function as a thin wrapper.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/12_access.md
**API 44.10:** NOT FOUND
**Label:** official, not tested by us

### [VERSE-178] Automatic full names in published code
**Fact:** The compiler is to add full paths to every name by itself one day. The section is marked unreleased.
**Do:** Use `(local:)` and path qualifiers yourself where names clash.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/16_modules.md
**API 44.10:** NOT FOUND
**Label:** official, not tested by us

### [VERSE-179] ConcatenateMaps merges exactly two maps
**Fact:** `ConcatenateMaps(A, B)` returns both maps in one, and the second wins on a shared key.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/03_containers.md
**API 44.10:** `ConcatenateMaps` NOT FOUND
**Label:** official, not tested by us

### [VERSE-180] A classifiable_subset that can change
**Fact:** The book describes `MakeClassifiableSubsetVar()` with `Add` and `Remove[]`. Only the fixed set is in the API files.
**Do:** Build a new set with `MakeClassifiableSubset` when the contents change.
**Source:** https://raw.githubusercontent.com/verselang/book/main/docs/11_types.md
**API 44.10:** `MakeClassifiableSubsetVar` NOT FOUND; `MakeClassifiableSubset` found in `/Verse.org/Verse`
**Label:** official, not tested by us
