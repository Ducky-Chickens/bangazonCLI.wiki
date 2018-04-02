# Data ERD & Table Info
## Customers Table
### Active Customers
When they have ever placed an order.
#### Example SQL
If the below returns a value, they are active.
```
SELECT *
FROM Orders
WHERE {custoer_id} IN Orders.customerId;
```