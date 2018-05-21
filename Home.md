# Welcome to the Python-For-Q-Developers wiki!

Below tables contain [Python](https://www.python.org/) (including libraries [Numpy](http://www.numpy.org/) and [pandas](https://pandas.pydata.org/)) equivalent of a [Q](https://en.wikipedia.org/wiki/Q_(programming_language_from_Kx_Systems)) command. If you don't find something then probably there is no syntactic difference, for example, indexing a list is `l[i]` in both Python and [Q](https://en.wikipedia.org/wiki/Q_(programming_language_from_Kx_Systems)).


Notation:

&#x1F499;: Q is better, &#x1F49B;: Python is better

## Basics
| | command | Q | Python | Q example | Python example | comment |
| --- | --- | --- | --- | --- | --- | --- |
| | **assignment**| `:` | `=` | `a: 3` | `a= 3` | |
| | **boolean constants** | `1b` `0b` | `True` `False` | | | |
| | null values | | `None` | | | |
| | inifit values | | `math.inf` | | |
| &#x1F499;&#x1F499; | **type symbol** | `` ` `` | not supported | `` `foo`bar`` | | Python supports enum by class [Enum](https://docs.python.org/3/library/enum.html), but it there you need to provide the list of values during object creation. In Q symbol `` `foo`` is represented by an integer and all Q process contain a symbol map. This is a flexible, memory efficient and convenient feature |
| &#x1F49B; | **complex number** | not supported | `j` | | `3 + 4j` | |
| &#x1F49B; | **tuples** | not supported | comma is the separator | | 3, 1.0, "hello" | |
| &#x1F49B; | set | not supported | `set` | | {2, 3 , 2 , 4} | | 
| | **tables** | `([] )` | [DataFrame](https://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.html) in library [pandas](https://pandas.pydata.org/) | `([] col1: 1 2; col2: 3 4)` | `pd.DataFrame( {'col1': [1, 2], 'col2': [3, 4]})` | In Q data structure table is part of the language |
| &#x1F49B; &#x1F49B; | Class | not supported | Class | | `class ClassName: ...` | |

## Operators
| | command | Q | Python | Q example | Python example | comment |
| --- | --- | --- | --- | --- | --- | --- |
| | **comparison** | `=` | `==` | `3 = 5` | `3 == 5` | |
| | **integer division** | `div` | `/` | `7 div 5` | `7 / 5` | |
| | **length of list/dictionary/table** | `count` | `len` | `count l` | `len(l)` | |
| &#x1F499; | **applying monadic function on a list** | `each` | `map` | `f each l` | `map(f, l)` | You can omit keyword *each* in Q if `f` handles lists as input (most built in functions like `neg`, `log`, etc.) for example `log li` works fine. Python is not that flexible, try `math.log(li)` |

## Lists
| | command | Q | Python | Q example | Python example | comment |
| ---| --- | --- | --- | --- | --- | --- |
| | creating **general list** | `( )` with separator `;` | `[ ]` with separator `,` | `l: (3; 1.0;  "hello")` | `l = [3, 1.0, "hello"]` | |
| &#x1F499; | creating **list of numbers** | whitespace is the separator | `[ ]` with separator `,` | `li: 3 1 2` | `li = [3, 1,  2]` | Q saves you some typing |
| &#x1F49B; | list of a single item | keyword `enlist` | no special treatment | enlist 3 | [3] | Need to use `enlist` is confusing |
| list of generated ints | `til` | `range` and `list` | `til 3 | list(range(3)) | |
| | find first | `?` | `index` | `3 ? l` | `l.index(3)` | |
| &#x1F499; | find all | `=` `where` | | `where 3 = l` | `[i for i, x in enumerate(l) if x == "3]` | |
| | **append** | `,:` | `append` | `l,: 3` | `l.append(3)` | |
| &#x1F499; | **extend** | `,:` | `extend` | `l1,: l2` | `l1.extend(l2)` | Q implements polymorphism better |
| &#x1F49B; | **insert into middle** | achieved by three operators: `#` `,` and `_` | `insert` | `(i#l), x, i_l` | `l.insert(i, x)` |
| &#x1F49B; | pop last element | not supported | `pop` | | l.pop() | |
| &#x1F49B; | remove value <td rowspan=2> `:` and `except` </td> | `remove` | l: l except 3| l.remove(3) | | 
| &#x1F499; | remove multiple values | | l1: l1 except l2 | | | 
| &#x1F499; | **unique values** | `distinct` <td rowspan=3> manually convert to [set](https://docs.python.org/3/tutorial/datastructures.html#sets) </td> | `distinct l` | `list(set(l))` | 
| &#x1F499; | **intersection** | `inter` | `l1 inter l2` | `list(set(l1) & set(l2))` or `set(l1).intersection(l2)` |
| &#x1F499; | **union** | `union` | `l1 union l2`| `list(set(l1) \| set(l2))` or `set(l1).union(l2)` |
| &#x1F499; | first/last element as monadic function | `first`/`last` | not supported | `first l` | | |
| | **first/last _n_ rows** | `#` | `[:]` | `15#l` `-3#l` | `l[:15]` `l[-3:]` | |
| &#x1F499; | **indexing by list** | same as index by number | workaround with for loop | l[0 3 9] | [l[i] for i in [0, 3, 9]]] | Q is more elegant and requires less typing. Class [array](https://docs.scipy.org/doc/numpy-1.14.0/reference/generated/numpy.array.html) in [Numpy](http://www.numpy.org/) also supports indexing by list |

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