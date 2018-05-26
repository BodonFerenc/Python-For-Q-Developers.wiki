# Look up
| | command | Q | Python | Q example | Python example | comment |
| --- | --- | --- | --- | --- | --- | --- |
| | **first _n_ rows of a table** | `#` | `head` | `15#t` | `t.head(15)` | |
| | **last _n_ rows of a table** | `#` | `tail` | `-3#t` | `t.tail(3)` | |
| | **concating list of tables into one table** | `raze` | `pd.concat` | `raze lt` | `pd.concat(lt)`| |

# New Columns
| | command | Q | Python | Q example | Python example | comment |
| --- | --- | --- | --- | --- | --- | --- |
| | sum of other colums specified by a list | `update` `sum` | | `t: update newCol: sum t l from t` | `df['newCol'] = df[l].sum(axis=1)` |
