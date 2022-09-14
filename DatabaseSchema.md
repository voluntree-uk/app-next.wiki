# Database Schema

At the moment we are using an sql database to store the data. Namely the implementation is [supabase](https://supabase.com/) but in the future we could be using a different sql service.

## Table Definitions

Currently we have four tables as seen in the entity relationship diagram below:

![Supbase Schema (2)](https://user-images.githubusercontent.com/16266257/190194994-9b4b72e4-35dc-43af-9860-727a066e5a15.png)

And here are the table definitions:

```sql
create table profiles (
  user_id uuid default uuid_generate_v4() primary key,
  created_at timestamp default now(),
  updated_at timestamp default now(),
  username varchar,
  avatar_url varchar,
  name varchar,
  surname varchar,
  dob date default now()
);

create table workshops (
  id bigint not null primary key,
  user_id uuid references profiles (user_id),
  created_at timestamp default now(),
  name text,
  description text,
  category text,
  house text,
  street text,
  postcode text,
  virtual boolean
);

create table slots (
  id bigint not null primary key,
  workshop_id bigint references workshops (id),
  created_at timestamp default now(),
  date date default now(),
  start_time time,
  end_time time,
  capacity numeric,
  at_capacity boolean not null
);

create table bookings (
  id bigint not null primary key,
  slot_id bigint references slots (id),
  workshop_id bigint references workshops (id),
  user_id uuid references profiles (user_id),
  created_at timestamp default now()
);
```