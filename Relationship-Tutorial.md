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