Team CRM for Railway

1. Create a GitHub repo.
2. Upload these files.
3. In Railway, click New Project.
4. Choose Deploy from GitHub repo.
5. Select your repo.
6. Add a PostgreSQL service to the same Railway project.
7. In the web service Variables tab, add:
   - TEAM_CRM_SECRET = any long random string
   - DATABASE_URL = the connection string from Railway Postgres
8. Open the web service URL.
9. Go to /register and create the first account.

This package uses Flask + PostgreSQL and does not use Supabase or Firebase.
