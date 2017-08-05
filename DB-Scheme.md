### Spot Instance Price Table

`__db__ = "dynamoDB"`

`__tablename__ = "SpotPrice"`

| key | type | description |
| :-: | :--: | ----------- |
| timestamp | number (partition) | UNIX Epoch Timestamp |
| *$(az_name)* | number | Spot Price by AZ |


### Current Instance Price Table

`__db__ = "dynamoDB"`

`__tablename__ = "CurrentPrice"`

| key | type | description |
| :-: | :--: | ----------- |
| timestamp | number (partition) | UNIX Epoch Timestamp |
| price | number | Current Instance Price |
| run_count | number | Total log count |
| total_price | number | Total Price sum |

