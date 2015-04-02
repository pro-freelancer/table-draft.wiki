Welcome to the table-draft wiki!

used to fix the database.

select @i := 10;
update customcms_fields set parent = 26, ordertable = (select @i := @i + 10) where id between 26 and 124 and table_id = 2