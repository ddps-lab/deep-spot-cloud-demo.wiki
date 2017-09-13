### Scheme
 ElasticSearch Mapping Document


### Spot Instance Price Index

`__index__ = "price-spotinstance"`

| key | type | description |
| :-: | :--: | ----------- |
| timestamp | number (partition) | UNIX Epoch Timestamp |
| *$(az_name)* | number | Spot Price by AZ |


### Current Instance Log Table

`__db__ = "dynamoDB"`

`__tablename__ = "CurrentInstance"`

| key | type | description |
| :-: | :--: | ----------- |
| timestamp | number (partition) | UNIX Epoch Timestamp |
| az | string | Current AZ |
| price | number | Current Instance Price |
| step | number | Train Step |
| run_count | number | Total log count |
| total_price | number | Total Price sum |


### Migration Route Table

`__db__ = "dynamoDB"`

`__tablename__ = "CurrentInstance"`

| key | type | description |
| :-: | :--: | ----------- |
| timestamp | number (partition) | UNIX Epoch Timestamp |
| instance_id | string | Instance ID |
| az | string | AZ of Migrated Instance |
| price_at_migrate | number | Spot price at migrate |

