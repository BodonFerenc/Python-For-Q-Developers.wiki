# Creation

| | command | Q | Python | Q example | Python example | comment |
| --- | --- | --- | --- | --- | --- | --- |
| | creating **dictionary** | `!` | `{ }` | ``m: `a`b`c!3 1 2`` | `m = {"a": 3, "b": 1, "c": 2}` | |
| &#x1F49B; | dictionary of a **single item** | keyword `enlist` | no special treatment | ``enlist[`a]!enlist 3`` | `{"a":3}` | Need of using `enlist` is confusing |
| &#x1F499; | **from two lists** | `!` | `dict + zip` | `keyList!valueList` | `dict(zip(keyList, valueList))` | |
| &#x1F49B; | creating dictionary **from list of pairs** | | `dict` | | `dict([('sape', 4139), ('guido', 4127)])` | |

# Operations
| | command | Q | Python | Q example | Python example | comment |
| --- | --- | --- | --- | --- | --- | --- |
| &#x1F499; | **sort dictionary by value ascendingly** | `asc` | `sorted`, package: [operator](https://docs.python.org/3/library/operator.html) | `asc m` | `sorted(m.items(), key=operator.itemgetter(1))` | |
