# Naming convention

All of schema files are under pkg/db/schema with the name which follows following convention

```
V${major version}_${minor version}_${version name}.sql
```

e.g.
V1__Create_person_table.sql

# Migration

you can update db schema by executing following command 

```
flyway migrate
```

for other options, please refer to [reference](https://flywaydb.org/documentation/commandline/migrate)

# update db schema

special notes for updating db schema

To achieve zero downtime migration, following conditions should be followed by all of developers

+ tables and fields should not be deleted directly. Please add a new field and migrate data using shards instead
+ type of the fields should not be altered.

# Reference

[Migrating to Microservice Databases - From Relational Monolith to Distributed Data](https://developers.redhat.com/promotions/migrating-to-microservice-databases/)
