This page will explain the schema that is used to store the metadata of the callgraphs.

# Database
We decided to use [PostgreSQL](https://www.postgresql.org/docs/12/release-12.html) version 12 or higher because it has some very useful features that we utilize (like extensive JSON data type support).

# Schema
Depicted below is the E/R diagram of the metadata database schema we have devised:
![FASTEN Metadata Database Schema](https://user-images.githubusercontent.com/8766163/77757122-e8851b80-7030-11ea-9398-dbc9d55da9eb.png)

# SQL to create database tables
Here is the SQL code that is used to create all tables described above in the diagram with all required keys and contraints.
```sql
CREATE TABLE packages
(
    id           BIGSERIAL PRIMARY KEY,
    package_name TEXT NOT NULL,
    forge        TEXT NOT NULL,
    project_name TEXT,
    repository   TEXT,
    created_at   TIMESTAMP
);

CREATE TABLE package_versions
(
    id           BIGSERIAL PRIMARY KEY,
    package_id   BIGINT NOT NULL REFERENCES packages (id),
    version      TEXT   NOT NULL,
    cg_generator TEXT   NOT NULL,
    created_at   TIMESTAMP,
    metadata     JSONB
);

CREATE TABLE dependencies
(
    package_version_id BIGINT NOT NULL REFERENCES package_versions (id),
    dependency_id      BIGINT NOT NULL REFERENCES packages (id),
    version_range      TEXT[] NOT NULL
);

CREATE TABLE modules
(
    id                 BIGSERIAL PRIMARY KEY,
    package_version_id BIGINT NOT NULL REFERENCES package_versions (id),
    namespaces         TEXT   NOT NULL,
    sha256             BYTEA,
    created_at         TIMESTAMP,
    metadata           JSONB
);

CREATE TABLE callables
(
    id               BIGSERIAL PRIMARY KEY,
    module_id        BIGINT REFERENCES modules (id),
    fasten_uri       TEXT    NOT NULL,
    is_resolved_call BOOLEAN NOT NULL,
    created_at       TIMESTAMP,
    metadata         JSONB
);

CREATE TABLE edges
(
    source_id BIGINT NOT NULL REFERENCES callables (id),
    target_id BIGINT NOT NULL REFERENCES callables (id),
    metadata  JSONB
);

CREATE INDEX packages_compound_index ON packages (package_name, forge);
CREATE INDEX package_versions_compound_index ON package_versions (package_id, version, cg_generator);
CREATE INDEX dependencies_compound_index ON dependencies (package_version_id, dependency_id, version_range);
CREATE INDEX modules_compound_index ON modules (package_version_id, namespaces);
CREATE INDEX callables_compound_index ON callables (fasten_uri, is_resolved_call);
CREATE INDEX edges_compound_index ON edges (source_id, target_id);
```