This page will explain the schema that is used to store the metadata of the callgraphs.

# Database
We decided to use [PostgreSQL](https://www.postgresql.org/docs/12/release-12.html) version 12 or higher because it has some very useful features that we utilize (like extensive JSON data type support).

# Schema
Depicted below is the E/R diagram of the metadata database schema we have devised:
![FASTEN Metadata Database Schema](https://user-images.githubusercontent.com/8766163/77630615-a2a25780-6f4b-11ea-8c70-dc39f5313f29.png)

# SQL to create database tables
Here is the SQL code that is used to create all tables described above in the diagram with all required keys and contraints.
```sql
CREATE TABLE packages(
	id		BIGSERIAL PRIMARY KEY,
  	package_name	TEXT NOT NULL,
  	forge		TEXT NOT NULL,
	project_name	TEXT,
	repository	TEXT,
  	created_at   	TIMESTAMP
);

CREATE TABLE package_versions(
        id		BIGSERIAL PRIMARY KEY,
        package_id	BIGINT NOT NULL REFERENCES packages(id),
        version         TEXT NOT NULL,
        cg_generator	TEXT NOT NULL,
        created_at	TIMESTAMP,
        metadata 	JSONB
);

CREATE TABLE dependencies(
        package_id       BIGINT NOT NULL REFERENCES package_versions(id),
        dependency_id    BIGINT NOT NULL REFERENCES packages(id),
        version_range    TEXT[] NOT NULL
);

CREATE TABLE modules(
	id	    BIGSERIAL PRIMARY KEY,
	package_id  BIGINT NOT NULL REFERENCES package_versions(id),
	namespaces  TEXT NOT NULL,
  	sha256      BYTEA,
  	created_at  TIMESTAMP,
  	metadata    JSONB
);

CREATE TABLE callables(
	id		    BIGSERIAL PRIMARY KEY,
	module_id	    BIGINT REFERENCES modules(id),
	fasten_uri	    TEXT NOT NULL,
	is_resolved_call    BOOLEAN NOT NULL,
  	created_at  	    TIMESTAMP,
	metadata	    JSONB
);

CREATE TABLE edges(
	source_id    BIGINT NOT NULL REFERENCES callables(id),
	target_id    BIGINT NOT NULL REFERENCES callables(id),
	metadata     JSONB
);
```