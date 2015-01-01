If you want to select a filter manually each time you view a query, you can add a filter:

    SELECT x,y, dim as "dim::filter"
    FROM my_awesome_table
    GROUP BY dim

this will allow the viewing user to select DIM, and then query the database GROUPing by that selection.