![](https://www.notion.so/DB-10455a0176f94607803c84505d10c2df#07ede3f3fed04a2ba04de4de8aa19e0f)
포트: 1234

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f214d605-262c-4490-8c1e-b0669c16a1e8/db.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f214d605-262c-4490-8c1e-b0669c16a1e8/db.png)

### DB 선언문 - 1차

```sql
create table userdata(

user_id varchar2(100),

user_pwd varchar2(100),

user_name varchar2(100),

user_loc_latitude varchar2(100),

user_loc_longitude varchar2(100) 

constraint user_id primary key (user_id));

---

create table wear(

wear_no int not null auto_increment primary key,

user_id varchar2(100),

wear_date date,

temp_code int,

wear_code int,

like_no int,

eval char(1) constraint boolean_verified_ck check(verified in ('Y','N'));

---

create table temperature(

temp_range int,

temp_code int));

---

create table clothes(

wear_code int,

outer_wear varchar2(100),

top_wear varchar2(100),

bottom_wear varchar2(100));

---

create table clothes_images(

outer_image varchar2(1000),

top_iamge varchar2(1000),

bottom_image varchar2(1000)
);
```