The requirement is to read the data using a collection of input data from multiple columns.
<br>To understand this refer this question on [stackoverflow](https://stackoverflow.com/questions/78486576/read-details-based-on-collection-of-multiple-columns-in-sql)


         -- create---
         CREATE TABLE LEAGUE (
             id INTEGER PRIMARY KEY,
             name TEXT NOT NULL
         );


         -- insert------`
         INSERT INTO LEAGUE VALUES (1, 'EPL'), (2, 'IPL'), (3, 'CPL'), (4, 'BPL'), (5, 'BBL');

         -- fetch-----
         SELECT * FROM LEAGUE;

         -- create ---
         CREATE TABLE PLAYERS (
               id INTEGER PRIMARY KEY,
               league_id INTEGER,
               last_name TEXT NOT NULL,
               first_name TEXT NOT NULL
               );

         -- insert ---`
         INSERT INTO PLAYERS (id, league_id, last_name, first_name) VALUES`
                  (1, 1,'Silva','Thiago'),
                  (2, 2,'Silva', 'Thiago'),
                  (3, 3,'Silva','Thiago'),
                  (4, 1,'Lampard','Frank'),
                  (5, 2,'Lampard','Frank'),
                  (6, 1,'Caballero','Willy'),
                  (7, 2,'Caballero','Willy'),
                  (8, 3,'Caballero','Willy'),
                  (9, 4,'Caballero','Willy'),
                  (10, 5,'Caballero','Willy'),
                  (11, 4,'Mount','Mason');

         -- fetech ---
         SELECT * FROM PLAYERS;

To sql query to know the league details for the supplied list of players is shown below:

         SELECT lt.id, lt.name, array_agg(DISTINCT pd.last_name order by pd.last_name )
         FROM league lt
         JOIN players pd ON lt.id = pd.league_id
         WHERE (pd.last_name = 'Silva' AND pd.first_name = 'Thiago')
           OR (pd.last_name = 'Lampard' AND pd.first_name = 'Frank')
           OR (pd.last_name = 'Caballero' AND pd.first_name = 'Willy')
         GROUP BY lt.id, lt.name
         HAVING count(*) = 3;
                         
Change the count matching with the number of players in the where clause.
