### EXISTS::

          
            1.  select c.customer_id cust_id, c.last_name
                from customer c 
                inner join payment p on p.customer_id = c.customer_id
                order by cust_id;

<img src="images/InnerJoin-Exists-1.jpg" alt="inner-join-1"/>

            2.  select c.customer_id cust_id, c.last_name from customer c 
                where exists (
                       select 1 from payment p where p.customer_id = c.customer_id
                ) order by cust_id;

	
   The difference is query 2 returns at most one row for each row in the customer table even though there are some corresponding rows in the payment table. To see this in action