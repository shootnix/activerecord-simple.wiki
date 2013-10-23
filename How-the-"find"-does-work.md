The "find" method provides you search any data in your database. It supports a several ways to do it:
- by empty parameters
- by the primary key
- by several primary keys
- by parameters
- by conditions

Let's look on all of this ways.

Important thing
---------------

You have to remember one thing: the find method doesn't get data from the database, it's tries to prepare
a statement for sql-request. To fetch data from database you should use method "fetch".

    my $not_fetched_data = Person->find(...);
    my @persons = $not_fetched_data->fetch();

Of course, you may write something like this:

    my @persons = Person->find(...)->fetch();

Find by parameters
------------------

Searching by parameters useful if you want to fetch from the database some records with values that you specify in parameters as a hashref:

    my @persons = Person->find({ city => 'NY' })->fetch();

This code is the same as:

    select * from person where city = 'NY';

By adding a new key-value in parameters, we add another statement with "=" operator in SQL:

    my @persons = Person->find({ city => 'NY', age => 21 })->fetch();

is equal:

    select * from person where city = 'NY' and age = 21;

Find by empty parameters
------------------------

If you will not define any parameter in method "find" it will return all records from the table.

Find by condition
-----------------

If you want more complicated conditions in your request, use find like that:

    my @persons = Person->find('age > ?', 21)->fetch();

This parameters just added to the end of the sql-query:

    select * from person where age > 21;

So, you can make the condition as complex as you want:

    my @persons = Person->find('age > ? or city = ?', 21, 'NY')->find();

Find by primary keys
--------------------

Just specify in the arrayref all primary keys of the records that you want to retrieve from the database:

    my @persons = Person->find([1, 34, 21, 3, 2])->fetch();

Find by primary key (method "get")
-------------------------

NOTE: This method doesn't require method "fetch", you will immediately receive the object.   

Just put into parameters of the method a value of the primary key and you'll get a new instance with all fields:

    my $person = Person->get(1);
    say $person->name;

Sorting, limiting and offsetting
--------------------------------

All methods that needs the "fetch" can be use the special sorting methods "order_by", "asc", "desc".

    my @cars = Car->find({ type => 'truck' })->order_by('color')->fetch();
    # .. or
    my @cars = Car->find({ type => 'truck' })->order_by('color', 'size')->asc->fetch();  

Also you can use "limit" and "offset" methods:

    my @two_cars = Car->find()->limit(2)->offset(10)->fetch;