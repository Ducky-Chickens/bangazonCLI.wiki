# Data ERD & Table Info
![Data ERD](https://raw.githubusercontent.com/Ducky-Chickens/bangazonCLI/master/bangazonCLI.png)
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