ActiveRecors::Simple Relations
==============================

You can use two types of relations: "one to many" and "one to one". But if you use "one to many" connection on both sides of your records, you can get relation "many to many".

Setup of relations
==================

It's very easy:

    __PACKAGE__->relations({
        relation_name => {
            class => 'My::Class',
            type  => 'one', # or many
            foreign_key => 'fkey'
        }
    });

And then, you can use this relation in your code:

    say $foo->relation_name->some_field_of_my_class;

Relation specific
=================

Actually, code above - is a short version of that:

    say My::Class->find({ fkey => $foo->fkey })->fetch->some_field_of_my_class;

But not exactly the same: the "find" method is calling only once. After the object found, it will be stored in your accessor, that you called, e.g., "relation_name".

When you calling relation key as a method of your object, you just calling the "find" method of connected class. And thereafter you must use relations of type "one to many" like that:

    my @bars = $foo->bars->fetch();

Every relations call returned an instance of connected table, so you can actually do this things:

    $foo->relation_name->another_field_of_my_class('new value')->save();

And boom, it's work!
