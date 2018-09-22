Rough overview of things wanted to be added

# Steps in rough order
- (MVP) Jupyter Support added to `docker-compose` scripts, probably with some simple examples
  - Workflow would at this stage include exporting pandas dataframes as SQLite databases, then manually adding them in Superset.
- (Doable next step) Add ability to export pandas dataframes as SQLite and have Superset automatically pick them up
  - Possibly need to create a module to help this interaction become seamless
- (very long term) Add ability to export pandas dataframes as Apache Arrow objects, then Superset automatically can read from it