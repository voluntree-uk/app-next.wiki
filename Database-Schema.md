At the moment we are using an sql database to store the data. Namely the implementation is [supabase](https://supabase.com/) but in the future we could be using a different sql service.

## Table Definitions

Currently we have four tables as seen in the entity relationship diagram below:

![Supbase Schema](https://github.com/voluntree-uk/app-next/assets/16266257/a612edf1-027c-4023-b15f-06d1b3960bef)

And here are the table definitions:

```sql
create table profiles (
  created_at timestamp default now(),
  username character,
  avatar_url character,
  updated_at timestamp default now(),
  name character,
  surname character,
  dob date default now(),
  user_id uuid default uuid_generate_v4() primary key,
  hosted_workshops integer,
  email text not null,
  award_points numeric not null,
  rating numeric not null,
  reviews_received bigint not null
);

create table workshops (
  id bigint not null primary key,
  created_at timestamp default now(),
  name text,
  description text,
  category text,
  house text,
  street text,
  postcode text,
  virtual boolean,
  user_id uuid references profiles (user_id),
  city text,
  meeting_link text
);

create table slots (
  id bigint not null primary key,
  created_at timestamp default now(),
  workshop_id bigint references workshops (id),
  date date default now(),
  start_time time,
  end_time time,
  capacity numeric,
  at_capacity boolean not null
);

create table bookings (
  id bigint not null primary key,
  created_at timestamp default now(),
  slot_id bigint references slots (id),
  user_id uuid references profiles (user_id),
  review_rating smallint,
  review_comment text,
  workshop_id bigint references workshops (id)
);
```

## Postgres Remote Procedure Calls

Since supabase doesn't support transactions we have to make use of postgres functions to encapsulate transactional logic.

### Booking a Slot

The `book_slot` function will book a slot given the workshopID, slotID and userID. 

It returns a tuple `(success: boolean, message: text)`.

The function will fail when:
* The slot in question doesn't exist
* The slot in question is fully booked
* The user in question already has a booking for the given workshop


```sql
create or replace function book_slot(p_workshop_id int8, p_slot_id int8, p_user_id uuid) returns json as $$
  declare
    slot slots;
    slot_bookings int;
    existing_booking_id int8;
    spots_left int;
  begin
    -- Get the slot in question
    select * into slot from slots where id = p_slot_id and workshop_id = p_workshop_id;
    -- If this slot doesn't exist then fail
    if slot.id is NULL then
      return '[{"success": false,"message":"This slot doesnt exist"}]'::json;
    end if;
    -- if this slot is at capacity then fail
    if slot.at_capacity is true then
      return '[{"success": false,"message":"This slot is fully booked already"}]'::json;
    end if;
    -- Get the number of bookings for this slot
    select count(*) into slot_bookings from bookings where slot_id = p_slot_id and workshop_id = p_workshop_id;
    -- Check whether the user already has this workshop booked
    select id into existing_booking_id from bookings where workshop_id = p_workshop_id and user_id = p_user_id;
    -- If user has this workshop booked then fail
    if existing_booking_id > 0 then
      return '[{"success": false,"message":"This user has already booked this workshop"}]'::json;
    end if;
    -- Find out how many spots are left in this slot
    spots_left := slot.capacity - slot_bookings;
    -- If there are available slots then proceed
    if spots_left > 0 then
      -- Create a slot booking for this user
      insert into bookings (workshop_id, slot_id, user_id) values (p_workshop_id, p_slot_id, p_user_id);
      -- Check whether this was the last slot and if so mark the slot as at capacity
      if spots_left = 1 then
        update slots set at_capacity = true where id = p_slot_id;
      end if;
      return '[{"success": true,"message":"Successfully booked the slot for the user"}]'::json;
    end if;
      return '[{"success": false,"message":"This slot is fully booked already"}]'::json;
  end;
$$ language plpgsql;
```

### Cancel Booking

The `cancel_booking` function will delete the given booking from the database and mark it's slot as not at full capacity.

It returns a boolean marking the success of the method.

```sql
create or replace function cancel_booking(p_booking_id int8) returns boolean as $$
  declare
    booking bookings;
    slot slots;
  begin
    -- Get the booking in question
    select * into booking from bookings where id = p_booking_id;
    -- If this booking doesn't exist then fail
    if booking.id is NULL then
      return false;
    end if;
    -- Get the slot of this booking
    select * into slot from slots where id = booking.slot_id;
    -- Remove the booking
    delete from bookings where id = booking.id;
    -- Mark the slot as NOT at capacity
    update slots set at_capacity = false where id = slot.id;
    -- Return success
    return true;
  end;
$$ language plpgsql;
```

### Update User Rating

The `update_user_rating` function updates the user rating based on the review submitted in the booking with the provided booking id. It will fail if the host profile cannot be identified or if the booking in question doesn't have a review attached to it.

```sql
create or replace function update_user_rating (p_booking_id integer) returns boolean as $$
  declare
    d_booking_review numeric;
    d_user_id uuid;
    d_user_rating numeric;
    d_user_reviews_received bigint;
    d_new_user_rating numeric;
    d_new_user_reviews_received bigint;
  begin
    -- Get the data
    select bookings.review_rating, profiles.user_id, profiles.rating, profiles.reviews_received 
    into   d_booking_review,       d_user_id,        d_user_rating,   d_user_reviews_received 
    from bookings 
      inner join slots ON bookings.slot_id = slots.id 
      inner join workshops ON slots.workshop_id = workshops.id 
      inner join profiles ON workshops.user_id = profiles.user_id 
    where bookings.id = p_booking_id;
    
    -- If this user doesn't exist then fail
    if d_user_id is NULL then
      raise exception 'host for this booking not found';
      return false;
    end if;

    -- If the booking isn't reviewed fail otherwise compute new rating
    if d_booking_review is NULL then
      raise exception 'review for this booking not found';
      return false;
    else
      d_new_user_reviews_received := d_user_reviews_received + 1;
      d_new_user_rating := (d_user_rating * d_user_reviews_received + d_booking_review) / d_new_user_reviews_received;
      update profiles set rating = d_new_user_rating, reviews_received = d_new_user_reviews_received where user_id = d_user_id;
      return true;
    end if;

  end;
$$ language plpgsql;
```

### Increment Hosted Workshops Counter

The `increment_hosted_workshops` function will increment the `hosted_workshops` value for the profile with the given uuid.

```sql
create function increment_hosted_workshops (id uuid)
returns void as
$$
  update profiles
  set hosted_workshops = hosted_workshops + 1
  where user_id = id;
$$
language sql volatile;
```

### Decrement Hosted Workshops Counter

The `decrement_hosted_workshops` function will decrement the `hosted_workshops` value for the profile with the given uuid.

```sql
create function decrement_hosted_workshops (id uuid)
returns void as
$$
  update profiles
  set hosted_workshops = hosted_workshops - 1
  where user_id = id;
$$
language sql volatile;
```

### Check whether user owns workshop

The `is_user_workshop` function will check whether the the workshop with the id of `p_workshop_id` is owned by `p_user_id`

```sql
create or replace function is_user_workshop(p_workshop_id int8, p_user_id uuid) returns boolean as $$
  declare
    workshop workshops;
  begin
    -- Get the workshop in question
    select * into workshop from workshops where id = p_workshop_id;
    -- If this workshop doesn't exist then fail
    if workshop.id is NULL then
      return false;
    end if;
    -- If this workshop belongs to user p_user_id then return true otherwise false
    if workshop.user_id = p_user_id then
      return true;
    else
      return false;
    end if;
  end;
$$ language plpgsql;
```
### Check whether user has profile

The `has_user_profile` function will check whether the the user with the id of `p_user_id` has a profile.

```sql
create or replace function has_user_profile(p_user_id uuid) returns boolean as $$
  declare
    profile profiles;
  begin
    -- Get the profile in question
    select * into profile from profiles where user_id = p_user_id;
    -- If this profile doesn't exist then fail
    if profile.user_id is NULL then
      return false;
    else
      return true;
    end if;
  end;
$$ language plpgsql;
```


## Row Level Security

Supabase uses a notion of row level security policies to restric access to each table's operations. Below are policies applied to each table.

### Profiles

```sql
-- Enable Row Level Security
ALTER TABLE "public"."profiles" ENABLE ROW LEVEL SECURITY;

-- Allow reading to everyone
CREATE POLICY "Enable read access for all users" ON "public"."profiles"
AS PERMISSIVE FOR SELECT
TO public
USING (true);

-- Allow inserts to authorised users
CREATE POLICY "Enable insert for authenticated users only" ON "public"."profiles"
AS PERMISSIVE FOR INSERT
TO authenticated
WITH CHECK (true);

-- Allow updates only to user's own profile
CREATE POLICY "Enable update only to user's own profile" ON "public"."profiles"
AS PERMISSIVE FOR UPDATE
TO public
USING (auth.uid() = user_id)
WITH CHECK (auth.uid() = user_id);

-- Allow deletes only to user's own profile
CREATE POLICY "Enable delete to user's own profile" ON "public"."profiles"
AS PERMISSIVE FOR DELETE
TO public
USING (auth.uid() = user_id);
```

### Workshops

```sql
-- Enable Row Level Security
ALTER TABLE "public"."workshops" ENABLE ROW LEVEL SECURITY;

-- Allow reading to everyone
CREATE POLICY "Enable read access for all users" ON "public"."workshops"
AS PERMISSIVE FOR SELECT
TO public
USING (true);

-- Allow inserts to authorised users
CREATE POLICY "Enable insert for authenticated users only" ON "public"."workshops"
AS PERMISSIVE FOR INSERT
TO authenticated
WITH CHECK (true);

-- Allow updates only to user owned workshops
CREATE POLICY "Enable update only to user owned workshops" ON "public"."workshops"
AS PERMISSIVE FOR UPDATE
TO public
USING (auth.uid() = user_id)
WITH CHECK (auth.uid() = user_id);

-- Allow deletes only to user owned workshops
CREATE POLICY "Enable delete for users on their workshops" ON "public"."workshops"
AS PERMISSIVE FOR DELETE
TO public
USING (auth.uid() = user_id);
```

### Slots

```sql
-- Enable Row Level Security
ALTER TABLE "public"."slots" ENABLE ROW LEVEL SECURITY;

-- Allow reading to everyone
CREATE POLICY "Enable read access for all users" ON "public"."slots"
AS PERMISSIVE FOR SELECT
TO public
USING (true);

-- Allow inserts for workshops owned by the authorised user
CREATE POLICY "Enable insert for authenticated users only" ON "public"."slots"
AS PERMISSIVE FOR INSERT
TO authenticated
WITH CHECK (is_user_workshop(workshop_id, auth.uid()));

-- Allow updates for workshops owned by the authorised user
CREATE POLICY "Enable update only to user's own slots" ON "public"."slots"
AS PERMISSIVE FOR UPDATE
TO authenticated
USING (is_user_workshop(workshop_id, auth.uid()))
WITH CHECK (is_user_workshop(workshop_id, auth.uid()));

-- Allow deletes for workshops owned by the authorised user
CREATE POLICY "Enable delete to user's own slots" ON "public"."slots"
AS PERMISSIVE FOR DELETE
TO authenticated
USING (is_user_workshop(workshop_id, auth.uid()));
```

### Bookings

```sql
-- Enable Row Level Security
ALTER TABLE "public"."bookings" ENABLE ROW LEVEL SECURITY;

-- Allow reading to everyone
CREATE POLICY "Enable read access for all users" ON "public"."bookings"
AS PERMISSIVE FOR SELECT
TO public
USING (true);

-- Allow inserts to authorised users
CREATE POLICY "Enable insert for authenticated users only" ON "public"."bookings"
AS PERMISSIVE FOR INSERT
TO authenticated
WITH CHECK (true);

-- Allow updates only to user's own bookings
CREATE POLICY "Enable update only to user's own bookings" ON "public"."bookings"
AS PERMISSIVE FOR UPDATE
TO public
USING (auth.uid() = user_id)
WITH CHECK (auth.uid() = user_id);

-- Allow deletes only to user's own bookings
CREATE POLICY "Enable delete to user's own bookings" ON "public"."bookings"
AS PERMISSIVE FOR DELETE
TO public
USING (auth.uid() = user_id);
```