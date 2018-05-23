# Creation

| | command | Q | Python | Q example | Python example | comment |
| --- | --- | --- | --- | --- | --- | --- |
| | creating **dictionary** | `!` | `{ }` | ``m: `a`b`c!3 1 2`` | `m = {"a": 3, "b": 1, "c": 2}` | |
| &#x1F499; | creating dictionary **from two lists** | `!` | `dict + zip` | `keyList!valueList` | `dict(zip(keyList, valueList))` | |
| | creating dictionary **from list of pairs** | | `dict` | | `dict([('sape', 4139), ('guido', 4127)])` | |

# Operations
| | command | Q | Python | Q example | Python example | comment |
| --- | --- | --- | --- | --- | --- | --- |
| &#x1F499; | **sort dictionary by value ascendingly** | `asc` | `sorted`, package: [operator](https://docs.python.org/3/library/operator.html) | `asc m` | `sorted(m.items(), key=operator.itemgetter(1))` | |
