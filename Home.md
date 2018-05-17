Welcome to the Python-For-Q-Developers wiki!

Python equivalent of a Q command

# Basics
| command | Q | Python | Q example | Python example |
| --- | --- | --- | --- | --- |
| **assignment**| `:` | `=` | `a: 3` | `a= 3` |

# Basic datastructures
| command | Q | Python | Q example | Python example | comment |
| --- | --- | --- | --- | --- | --- |
| creating **general list** | `( )` with separator `;` | `[ ]` with separator `,` | `l: (3; 1.0;  "hello")` | `l = [3, 1.0, "hello"]` | |
| creating list of numbers | whitespace is the separator | `[ ]` with separator `,` | `li: 3 1 2` | `li = [3, 1,  2]` | Q saves you some typing |
| creating **map/dictionary** | `!` | `{ }` | ``m: `a`b`c!3 1 2`` | `m = {"a": 3, "b": 1, "c": 2}` | |
| creating **map/dictionary** from two lists | `!` | `dict + zip` | `keyList!valueList` | `dict(zip(keyList, valueList))` | |
