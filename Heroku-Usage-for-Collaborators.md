# Deployment
If you have access to the real Calories server, this is the easiest way to deploy to Heroku:

**UPDATE** - as of [#38](https://github.com/bobheadxi/calories/pull/38), the easiest way to deploy to Heroku is to simply run:
```
make deploy
```

Alternatively, the old-fashioned way:
1. Push your branch to `origin` (GitHub) and log in to [Heroku](https://www.heroku.com)
2. Go to the [deployment page](https://dashboard.heroku.com/apps/calories-staging/deploy/github) of the `calories-staging` app
4. Scroll down to "Deploy a GitHub branch" and select your branch
5. Notify the group that you are about to make a deploy and hit "deploy". You should now be able to interact with your version of the bot on the [Calories Facebook app](https://www.facebook.com/Calories-2066945410258565/).

Note that this process does require you to push the commit to GitHub first. You can push a commit to Heroku directly from your computer via the instructions on the README:
```
git push heroku your-branch-name:master
```

If you are doing trial-and-error deployments to make sure something work, make sure you use `git amend` to avoid unnecessary commits.

# Logs
You can access the server logs via:
```
heroku logs --tail
```
This will give you a live feed of a number of events that Heroku logs (HTTP requests, etc) as well as statements printed from `log.Print()`

# Database
### Local Testing Database
You can set up a local database by running:
```
make db
```
Unit tests for the `server` package will automatically point to this local database.

### Heroku Database
You can access the database via:
```
heroku pg:psql
```
This will allow you to perform SQL statements directly on the database. To view the `users` table, for example:
```sql
calories-staging::DATABASE=> table users;
```
Or to update the timezone of a user:
```sql
calories-staging::DATABASE=> update users set timezone=2 where name='Robert';
```