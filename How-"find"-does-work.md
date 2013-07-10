The "find" method provides you search any data in your database. It supports a several ways to do it:
- by the primary key (automatically fetched)
- by several primary keys
- by parameters
- by conditions

Let's look on all of this ways.

By parameters
-------------

You have to remember one thing: the find method doesn't get data from the database, it's tries to prepare
a statement for sql-request. To fetch data from database you should use method "fetch".

    my $not_fetched_data = Person->find({ city => 'NY' }); # preparing a request
    my @persons = $not_fetched_data->fetch(); # do the request

Of course, you may write something like this:

    my @persons = Person->find({ city => 'NY' })->fetch();

By the primary key
------------------

Just put into parameters of the method a value of the primary key and you'll get a new instance with all fields:

    my $person = Person->find(1);



 