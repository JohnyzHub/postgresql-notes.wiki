Welcome to the postgresql-notes wiki!
This is repo to take my sql and postgresql related notes.


To create a table quickly with some random data, we can use the below query:


     create table number_series(id int, seq_nbr decimal);
     insert into number_series
     select 1, random() from  generate_series(1,1000000)

The above query creates a new table number_series and adds a million random records for the same id 1.
