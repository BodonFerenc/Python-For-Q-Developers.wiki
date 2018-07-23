# Creation

| | command | Q | Python | Q example | Python example | comment |
| ---| --- | --- | --- | --- | --- | --- |
| | creating **general list** | `( )` with separator `;` <td rowspan=2> `[ ]` with separator `,` </td> | `l: (3; 1.0;  "hello")` | `l = [3, 1.0, "hello"]` | |
| &#x1F499; | creating **homogenious list** | whitespace is the separator | `li: 3 1 2` | `li = [3, 1,  2]` | Q saves you some typing |
| &#x1F49B; | list of a **single item** | keyword `enlist` | no special treatment | `enlist 3` | `[3]` | Need of using `enlist` is confusing |
| | list of pairs from two lists | `,` `'` | `zip` | `l1 ,' l2` | `zip(l1, l2)` | |
| &#x1F499; | list of generated ints | `til` <td rowspan=3> `range` and `list` </td> | `til 3` | `list(range(3))` | |
| &#x1F49B; | list of generated ints between | not supported, [workaround](https://github.com/BodonFerenc/Python-For-Q-Developers/blob/master/list.q#L3) exists | `3 + til 7-3` | `list(range(3,7))` | |
| &#x1F49B; | list of generated ints with steps | [workaround](https://github.com/BodonFerenc/Python-For-Q-Developers/blob/master/list.q#L9) exists | `4 + 2 * til (10 - 4) div 2` | `list(range(4,10, 2))` |

# Modification

| | command | Q | Python | Q example | Python example | comment |
| ---| --- | --- | --- | --- | --- | --- |
| | **append** | `,:` | `append` | `l,: 3` | `l.append(3)` | |
| &#x1F499; | **extend** | `,:` | `extend` | `l1,: l2` | `l1.extend(l2)` | Q implements polymorphism better |
| &#x1F49B; | **insert into middle** |  not supported, [workaround](https://github.com/BodonFerenc/Python-For-Q-Developers/blob/master/list.q#L16) exists | `insert` | `(i#l), x, i_l` | `l.insert(i, x)` |
| | delete by index | `#` | `del` | `l: (3#l), 4_l` | `del l[3]` | |
| | delete all | `#` | `clear` | `l: 0#l` | `l.clear()` | |
| &#x1F49B; | pop last element | not supported, [workaround](https://github.com/BodonFerenc/Python-For-Q-Developers/blob/master/list.q#L27) exists | `pop` | | `l.pop()` | |
| &#x1F49B; | remove value <td rowspan=2> `:` and `except` </td> | `remove` | `l: l except 3` | `l.remove(3)` | | 
| &#x1F499; | remove multiple values | | `l1 except l2` | `[e for e in l1 if e not in l2]` | | 

# Lookup

| | command | Q | Python | Q example | Python example | comment |
| ---| --- | --- | --- | --- | --- | --- |
| | find first | `?` | `index` | `l ? 3` | `l.index(3)` | |
| &#x1F499; | find multiple | `?` | not supported | `l ? 3 7` | | |
| &#x1F499; | find all occurrences | `=` `where` | | `where 3 = l` | `[i for i, x in enumerate(l) if x == "3]` | |
| &#x1F499; | position of all occurrences of elements | `group` | not supported | `group 1 2 1 3 3` | | |
| &#x1F499; | **unique values** | `distinct` <td rowspan=3> manually convert to [set](https://docs.python.org/3/tutorial/datastructures.html#sets) </td> | `distinct l` | `list(set(l))` | 
| &#x1F499; | **intersection** | `inter` | `l1 inter l2` | `list(set(l1) & set(l2))` or `set(l1).intersection(l2)` |
| &#x1F499; | **union** | `union` | `l1 union l2`| `list(set(l1) \| set(l2))` or `set(l1).union(l2)` |
| &#x1F499; | first/last element as monadic function | `first`/`last` | not supported | `first l` | | |
| | **first/last _n_ rows** | `#` | `[:]` | `15#l` `-3#l` | `l[:15]` `l[-3:]` | |
| &#x1F499;&#x1F499; | **indexing by list** | same as index by number | workaround with for loop | l[0 3 9] | [l[i] for i in [0, 3, 9]]] | Q is more elegant and requires less typing. Class [array](https://docs.scipy.org/doc/numpy-1.14.0/reference/generated/numpy.array.html) in [Numpy](http://www.numpy.org/) also supports indexing by list |

# Operators
| | command | Q | Python | Q example | Python example | comment |
| ---| --- | --- | --- | --- | --- | --- |
| | concatenation | `,` | `+` | `l1, l2` | `l1 + l2` | |
| | equivalence | `~` | `==` | `l1 ~ l2` | `l1 == l2` | |
| | empty list check | `count` | `not` | `0 = count l` | `not l` | |
| | lexicographical comparison | `not` `first` `iasc` | `<=` | `not first iasc (l1; l2)` | `l1 < l2` <td rowspan=2>In Q operators `<` and `*` is reserved for elementwise comparison </td>
| | list repetition | `raze` `enlist` | `*` | `raze 3#enlist l` | `3*l` |
| &#x1F499;&#x1F499; | elementwise operators | by design | not suported | | | |
| <td rowspan=2> sorting </td> | `asc` <td rowspan=2> `sorted` </td> | `asc l` | `sorted(l)` <td rowspan=2> inplace sorting in only supported in Python by function `sort`
| &#x1F499; | `desc` | `desc l` | `sorted(l, reverse=True)` | 
| &#x1F499; | overwrite null only | `^` | not supported | `(1 2) ^ 0N 4` | |

