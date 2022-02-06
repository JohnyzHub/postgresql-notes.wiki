### EXISTS ###

The **EXISTS** operator only cares about the number of rows returned from the subquery, not the content of the rows. This works similar to inner join.<br>To understand this clearly, Lets say there is a customer table with unique entries of customers.<br>A payment table that has payment history of each customer.
That means the payment table can have multiple entries for a given customer id.<br><br>Let's see how the **inner join** differs with **exists**.

            
![image](https://user-images.githubusercontent.com/17306379/152662911-f59dd734-50ce-488d-b8f1-4201145e7066.png) ![InnerJoin-Exists-3](https://user-images.githubusercontent.com/17306379/152662942-40112f4d-edd8-444b-bb44-bcf8843d506f.jpg)
	
<br>The difference is the right side query with **EXITS** returns at most one row for each row in the customer table even though there are some corresponding rows in the payment table. That's the reason the first query resulted duplicate entries where as the second query resulted the unique entries.<br><br>To prove this point let's add group by to both of the above SQL queries.

![InnerJoin-Exists-2](https://user-images.githubusercontent.com/17306379/152663150-1f79c8e9-2030-4eed-b5de-171a64af1f33.jpg) ![InnerJoin-Exists-4](https://user-images.githubusercontent.com/17306379/152663156-7f2d7f34-9729-48d2-b21e-cdb777b4c63d.jpg)

For the customer#1, The query on the left side has count 30 where as the right side resulted only 1. That means the inner join resulted an entry from customer table equals to the number of matching entries in payment table. 
 