Database setup
==============

Let's create a couple of simple tables in sqlite:

    create table artist (
        id         integer primary key autoincrement not null,
        name       varchar(255),
        label_id   integer references id (label) on delete cascade
    );

    create table cd (
        id       integer primary key autoincrement not null,
        title    varchar(255),
        release  varchar(4),
        label_id integer references id (label)
    );

    create table song (
        id       integer primary key autoincrement not null,
        title    varchar(255)
    );

    create table artist_cd (
        artist_id  integer not null references id (artist) on delete cascade,
        cd_id      integer not null references id (cd) on delete cascade
    );

    create table cd_song (
        song_id  integer not null references id (song) on delete cascade,
        cd_id    integer not null references id (cd) on delete cascade
    );

    create table label (
        id        integer primary key autoincrement not null,
        name      varchar(255)
    );

    create table rating (
        range      integer not null default 1,
        artist_id  integer references id (artist) on delete cascade
    );

Ok, now we a have several tables related each other in some way. Let's take a look.

One-to-One
==========

Artist and rating have relation type "one-to-one": one artist can have only one rating range it the same time. And only one of the rating position can belong to only one artist. One-to-one. Here's how it can be configured:

    # Artist.pm:
    __PACKAGE__->relations({ 
        rating => {
            class => 'Rating',
            type  => 'one'
            key   => 'artist_id'
        }
    });

    # Rating.pm:
    __PACKAGE__->relations({
        artist => {
            class => 'Artist',
            type  => 'one',
            key   => 'artist_id',
        }
    });

"artist_id" - it's a foreign key, that connects tables "artist" and "rating". 
Now you can use the code:

    my $artist = Artist->find({ name => 'John Cash' })->fetch;
    say $artist->rating->range; # number one ;-)

One-to-many and many-to-one
===========================

Let's take a look to another couple of tables: artist and label. An artist must have only one label, but one label cat have unlimited number of artists. This is connection "one-to-many" and "many-to-one". Configuration of this relationship:

    # Artist.pm:
    __PACKAGE__->relations({
        label => {
            class => 'Label',
            type  => 'one',
            key   => 'label_id',
        }
    });

    # Label.pm:
    __PACKAGE__->relations({
        artists => {
            class => 'Artist',
            type  => 'many',
            key   => 'label_id'
        }
    });

And then you can do:

    my $artist = Artist->find({ name => 'Bruno Mars' })->fetch;
    say $artist->label->name; # some label name
    # and
    my $label = Label->find({ name => 'Black Mesa Records' })->fetch;
    while ( my $artist = $label->artists->fetch ) {
        say $artist->name; # Mr. Freeman etc,
    }

Many-to-many
============

More complicated connections has "artist" and "cd". One artist can have more than one cd, and one cd can have more than one artists. So we have a special table "artist_cd" that connects tables "artist" and "cd".
As you can see, "artist" and "cd" doesn't have any foreign keys - it only "artist_cd" does.

To make connections between tables "artist" and "cd" we have to create class ArtistCD.pm:

    # ArtistCD.pm:
    __PACKAGE__->relations({
        artist => {
            class => 'Artist',
            type  => 'one',
            key   => 'artist_id'
        },
        cd => {
            class => 'CD',
            type  => 'one',
            key   => 'cd_id',
        },
    });

"artist_cd" related each of the table: "artist" and "cd" by rule "one-to-one". Let's connect Artist.pm and CD.pm (through ArtistCD.pm):

    # Artist.pm:
    __PACKAGE__->relations({
        albums => {
            class => { ArtistCD => 'CD' },
            type  => 'many',
        }
    });

    # CD.pm
    __PACKAGE__->relations({
        artists => {
            class => { 'ArtistCD' => 'Artist' },
            type  => 'many',
        },
    });

And now in your code:

    my $artist = Artist->find({ name => 'Metallica' })->fetch;
    while ( my $album = $artist->albums->fetch ) {
        say $album->title;
    }

    my $album = Artist->find({ title => 'The Best of Reggae music' })->fetch;
    while ( my $artist = $album->artists->fetch ) {
        say $artist->name;
    }

Change Relation Object
======================

Let's see on the $artist object:

    say $artist->label->name; ### let it be 'EMI'

The object $artist has a relation "label" - another object. Change object's relation object very simple:

    $artist->label(Label->new({ name => 'Sony Music' })->save)->save;
    # or
    $artist->label(Label->find({ name => 'Sony Music' })->fetch)->save;

One important thing is the relation object must be already in the database to link it with the "parent" object. You can create it from scratch or find it in the database.

That's it!