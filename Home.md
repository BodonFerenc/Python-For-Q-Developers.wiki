Welcome to the Python-For-Q-Developers wiki!

Below tables contain Python equivalent of a [Q](https://en.wikipedia.org/wiki/Q_(programming_language_from_Kx_Systems)) command. If you don't find something then probably there is no syntactic difference, for example, indexing a list is `l[i]` both in Python and [Q](https://en.wikipedia.org/wiki/Q_(programming_language_from_Kx_Systems)).

# Basics
| command | Q | Python | Q example | Python example | comment |
| --- | --- | --- | --- | --- | --- |
| **assignment**| `:` | `=` | `a: 3` | `a= 3` | |
| **boolean constants** | `1b` `0b` | `True` `False` | | | |
| **type symbol** | `` ` `` | not supported | `` `foo`bar`` | | Python supports enum by class [Enum](https://docs.python.org/3/library/enum.html), but it there you need to provide the list of values during object creation. In Q symbol `` `foo`` is represented by an integer and all Q process contain a symbol map. This is a flexible, memory efficient and convenient feature |
| **tuples** | not supported | comma is the separator | | 3, 1.0, "hello" | |


# Basic datastructures
| command | Q | Python | Q example | Python example | comment |
| --- | --- | --- | --- | --- | --- |
| creating **general list** | `( )` with separator `;` | `[ ]` with separator `,` | `l: (3; 1.0;  "hello")` | `l = [3, 1.0, "hello"]` | |
| creating **list of numbers** | whitespace is the separator | `[ ]` with separator `,` | `li: 3 1 2` | `li = [3, 1,  2]` | Q saves you some typing |
| creating **dictionary** | `!` | `{ }` | ``m: `a`b`c!3 1 2`` | `m = {"a": 3, "b": 1, "c": 2}` | |
| creating **dictionary** from two lists | `!` | `dict + zip` | `keyList!valueList` | `dict(zip(keyList, valueList))` | |

# List operations
| command | Q | Python | Q example | Python example | comment |
| --- | --- | --- | --- | --- | --- |
| **append** | `,:` | `append` | `l,: 3` | `l.append(3)` | |
| **extend** | `,:` | `extend` | `l1,: l2` | `l1.extend(l2)` | Q implements polimorphism better |