# Data Dictionary

| Sheet | Primary key | Description |
|---|---|---|
| Branches | Branch_ID | Five operating branches |
| Customers | Customer_ID | Customer master and segment |
| Products | Product_ID | Product catalogue, cost and selling price |
| Employees | Employee_ID | Employee master and assigned branch |
| Raw_Orders | Order_ID | 2,000 order transactions |
| Payments | Payment_ID | Invoice/payment status and outstanding amount |
| Inventory | Inventory_ID | Branch-product stock snapshot |
| Holidays | Holiday_Date | Holiday calendar for working-day calculations |

Foreign keys: Raw_Orders.Customer_ID -> Customers.Customer_ID; Product_ID -> Products.Product_ID; Employee_ID -> Employees.Employee_ID; Branch_ID -> Branches.Branch_ID. Payments.Order_ID -> Raw_Orders.Order_ID. Inventory.Branch_ID -> Branches.Branch_ID and Product_ID -> Products.Product_ID.
