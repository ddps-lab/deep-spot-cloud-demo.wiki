### Scheme 1
 이 DB 설계는 모든 DB를 DynamoDB로 사용한다는 전제를 가정하여 설계했습니다.
 모든 table의 key를 timestamp로 두어 시간 기준 data visualize를 용이하게 설계하였습니다.


### Spot Instance Price Table

`__db__ = "dynamoDB"`

`__tablename__ = "SpotPrice"`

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

