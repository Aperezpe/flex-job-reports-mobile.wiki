## Migrate sql schemas to another local repo. 
(from Youtube video: https://www.youtube.com/watch?v=nyX_EygplXQ&t=328s&ab_channel=activenode)

In the project where I have my schemas, I just do `supbase db diff local_changes` . This command will create a migrations file that then you can run against the remote supabase and apply any updates to the supabase project.



## Add `on_auth_user_created` trigger manually:
If I don't find a way on how to migrate the triggers inside auth.users table, I just need to add this trigger manually:

```sql
-- trigger the function every time a user is created
create trigger on_auth_user_created
  after insert on auth.users
  for each row execute procedure public.handle_user_registration();
```