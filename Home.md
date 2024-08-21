# Definition of done #

## Database ##

* Changes to the database structure must be made in the self-hosted supabase online instance, and then applied to local development with _npm run sync-database-structure_. This requires SUPABASE_DB_URL to be set correctly within the .env. (Data can be synchronized with _npm run sync-database-data_)
