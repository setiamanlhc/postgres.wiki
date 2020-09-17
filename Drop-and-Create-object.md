# Drop and Create View

```psql
do $$
begin
If exists (select 1 from pg_views where viewname = ‘myview’) THEN
 drop view myview;
 raise info ‘myview dropped successfully’;
end if;
end$$;

Create View myview

```