# Welcome to the Python-For-Q-Developers wiki!

Below tables contain [Python](https://www.python.org/) (including libraries [Numpy](http://www.numpy.org/) and [pandas](https://pandas.pydata.org/)) equivalent of a [Q](https://en.wikipedia.org/wiki/Q_(programming_language_from_Kx_Systems)) command. If you don't find something then probably there is no syntactic difference, for example, indexing a list is `l[i]` in both Python and [Q](https://en.wikipedia.org/wiki/Q_(programming_language_from_Kx_Systems)).


Notation:

&#x1F499;: Q is better, &#x1F49B;: Python is better

## Basics
| | command | Q | Python | Q example | Python example | comment |
| --- | --- | --- | --- | --- | --- | --- |
| | **assignment**| `:` | `=` | `a: 3` | `a= 3` | |

## Data types
| | command | Q | Python | Q example | Python example | comment |
| --- | --- | --- | --- | --- | --- | --- |
| | **boolean constants** | `1b` `0b` | `True` `False` | | | |
| | **null values** | `0N` `0n` `` ` `` | `None` | | | Q's null is typed |
| | **inifit values** | | `math.inf` | | |
| &#x1F499;&#x1F499; | **type symbol/category** | `` ` `` | not supported | `` `foo`bar`` | | Python supports enum by class [Enum](https://docs.python.org/3/library/enum.html), but it there you need to provide the list of values during object creation. In Q symbol `` `foo`` is represented by an integer and all Q process contain a symbol map. This is a flexible, memory efficient and convenient feature |
| &#x1F49B; | **complex number** | not supported | `j` | | `3 + 4j` | |

## Data Structures
| | command | Q | Python | Q example | Python example | comment |
| --- | --- | --- | --- | --- | --- | --- |
| &#x1F49B; | **tuples** | not supported | comma is the separator | | 3, 1.0, "hello" | |
| &#x1F49B; | **set** | not supported | `set` | | {2, 3 , 2 , 4} | | 
| | **tables** | `([] )` | [DataFrame](https://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.html) in library [pandas](https://pandas.pydata.org/) | `([] col1: 1 2; col2: 3 4)` | `pd.DataFrame( {'col1': [1, 2], 'col2': [3, 4]})` | In Q data structure table is part of the language |
| &#x1F49B; &#x1F49B; | **Class** | not supported | Class | | `class ClassName: ...` | |

## Operators
| | command | Q | Python | Q example | Python example | comment |
| --- | --- | --- | --- | --- | --- | --- |
| | **comparison** | `=` | `==` | `3 = 5` | `3 == 5` | |
| | **integer division** | `div` | `/` | `7 div 5` | `7 / 5` | |
| | **length of list/dictionary/table** | `count` | `len` | `count l` | `len(l)` | |
| &#x1F499; | **applying monadic function on a list** | `each` | `map` | `f each l` | `map(f, l)` | You can omit keyword *each* in Q if `f` handles lists as input (most built in functions like `neg`, `log`, etc.) for example `log li` works fine. Python is not that flexible, try `math.log(li)` |


## Dictionaries
| | command | Q | Python | Q example | Python example | comment |
| --- | --- | --- | --- | --- | --- | --- |
| | creating **dictionary** | `!` | `{ }` | ``m: `a`b`c!3 1 2`` | `m = {"a": 3, "b": 1, "c": 2}` | |
| &#x1F499; | creating **dictionary** from two lists | `!` | `dict + zip` | `keyList!valueList` | `dict(zip(keyList, valueList))` | |
| &#x1F499; | **sort dictionary by value ascendingly** | `asc` | `sorted`, package: [operator](https://docs.python.org/3/library/operator.html) | `asc m` | `sorted(m.items(), key=operator.itemgetter(1))` | |

## Tables
| | command | Q | Python | Q example | Python example | comment |
| --- | --- | --- | --- | --- | --- | --- |
| | **first _n_ rows of a table** | `#` | `head` | `15#t` | `t.head(15)` | |
| | **last _n_ rows of a table** | `#` | `tail` | `-3#t` | `t.tail(3)` | |
| | **concating list of tables into one table** | `raze` | `pd.concat` | `raze lt` | `pd.concat(lt)`| |