
![Screenshot 2024-07-09 at 6 44 00 AM](https://github.com/Sally-HuiWen/solo-capstone/assets/155256383/16c0c2b0-93b6-4fb1-b617-7f71eec3a9da)



Table users {
  id integer [primary key]
  firstName varchar(255) [not null]
  lastName varchar(255) [not null]
  username varchar(50) [not null, unique]
  hashedPassword varchar [not null]
  email varchar [not null, unique]
}

Table kids {
  id integer [primary key]
  user_id integer [ref: > users.id]//many-to-one
  name varchar(255) [not null]
  birthday date [not null]
  relationship varchar(50) [not null]
}

Table daily_logs {
  id integer [primary key]
  kid_id integer [ref: > kids.id]//many-to-one
  content varchar(2000) [not null]
  created_at date [not null]
}

Table daliy_log_images {
  id integer [primary key]
  daily_log_id integer [ref: > daily_logs.id]//many-to-one
  url varchar(2000)
  preview boolean [not null, default: false]
}

Table friends {
    id integer [primary key]
    user_id integer  [not null, ref: > users.id]//many-to-many
    friend_id integer [not null, ref: > users.id]//many-to-many
    status varchar(10) [not null] //'pending', 'accepted', 'declined'
}

Table comments {
  id integer [primary key]
  user_id integer [ref: > users.id]//many-to-one
  daily_logs_id integer [ref: > daily_logs.id]//many-to-one
  comment varchar(255) [not null]
  created_at date [not null]
}

Table development_records {
  id integer [primary key]
  kid_id integer [ref: > kids.id]//many-to-one
  height decimal [not null]
  weight decimal [not null]
  created_at date [not null]
}

Table likes {
  id integer [primary key]
  user_id integer [ref: > users.id]//many-to-many
  daily_log_id integer [ref: > daily_logs.id]//many-to-many
}


