![](https://ifh.cc/g/9Jga7y.png)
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