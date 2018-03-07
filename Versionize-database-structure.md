All of schema files are under pkg/db/schema with the name which follows following convention

```
V${major version}_${minor version}_${version name}.sql
```

e.g.
V1__Create_person_table.sql

and you can update db schema by executing following command 

```
flyway migrate
```

for other options, please refer to [reference](https://flywaydb.org/documentation/commandline/migrate)