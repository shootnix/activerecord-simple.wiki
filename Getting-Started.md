In this tutorial you will see how to start using ActiveRecord::Simple in your code. The tutorial covers very basic features to help you understand conception of using ActiveRecord::Simple.

First step: create a class
==========================

First of all: you don't need a schema specification in your perl-code. No dsl, no ugly hashes, nothing requires by default in the beginning. There is only a few parameters: "table_name" and "columns". You don't even need a primary key!

Your class have to be inherited from basic class ActiveRecord::Simple.
    
    package MyApp::Model::User; 
   
    use parent 'ActiveRecord::Simple';
 
    __PACKAGE__->table_name('users');
    __PACKAGE__->columns('id', 'first_name', 'last_name');

    1;

So, this is it.

PROFIT!
=======

The profit is in using of your class in your future code.

    use MyApp::Model::User;

You can create and save users:

    my $user = MyApp::Model::User->new({ first_name => 'Bob', last_name => 'Dylan' })->save();

You can read the user data:

    say $user->first_name;
    say $user->last_name;

You can update the user:

    $user->first_name('Bill')->last_name('Clinton')->save();

You can delete the user:

    $user->delete;

You can check the user:

    MyApp::Model::User->exists({ name => 'Phill' });

You can count users:

    say MyApp::Model::User->count('age > ?', 55);

You can search users:

    say for MyApp::Model::User->find('first_name = ?', 'Phill')->fetch;
    say for MyApp::Model::User->find({ name => 'Phill' })->fetch;

You don't need anymore to use this basics. If you need more, ActiveRecord::Simple can do much more, just read the docs and keep experimenting with your code.