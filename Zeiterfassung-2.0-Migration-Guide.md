##### Inhaltsverzeichnis  
[2.0.0 Migration](#2.0m1) 

# Before you start

The _Zeiterfassung_ needs ***Java 21 or later and a PostgreSQL 15.x or later***

<a name="2.0m1"/>

# 2.0.0 Migration

## Deprecation's from Zeiterfassung 1.x

Classes, methods and properties that were deprecated in Zeiterfassung 1.x have been removed in this release. Please ensure that you aren’t calling deprecated apis before upgrading.

## Configuration changes

Change:
* Remove `zeiterfassung.tenant.registration.rabbitmq.routing-key-deleted-two` - please use `zeiterfassung.tenant.registration.rabbitmq.routing-key-deleted-template` ([#472](https://github.com/urlaubsverwaltung/zeiterfassung/issues/472))
* Feedback Form is disabled now by default and must be enabled ([#499](https://github.com/urlaubsverwaltung/zeiterfassung/pull/499))
  ```yaml
  zeiterfassung:
    feedback:
      enabled: true
      email:
        to: <email-adress>
  ```

# 2.0.0 to 2.0.1 Migration

If you are
* using Postgres Version 13 or newer
* or migrating from 1.x directly to 2.0.1

you are fine. Otherwise read on...

Fixed:
* use custom uuid generation instead of newer postgres `gen_random_uuid` (https://github.com/urlaubsverwaltung/zeiterfassung/pull/540)

**Dump using pg_dump**

Create a dump from `zeiterfassung-2.0.0`, e.g.:

```bash
docker exec -i pg_container_name /bin/bash -c "PGPASSWORD=pg_password pg_dump --username pg_username database_name" > /desired/path/on/your/machine/dump.sql
```

**patch dump**

search for `gen_random_uuid()` in the dump file and replace it with the custom uuid generator:

```diff
CREATE TABLE public.working_time (
-    id uuid DEFAULT gen_random_uuid() NOT NULL,
+    id uuid DEFAULT uuid_in(overlay(overlay(md5(random()::text || ':' || clock_timestamp()::text) placing '4' from 13) placing to_hex(floor(random()*(11-8+1) + 8)::int)::text from 17)::cstring) NOT NULL,
);
```

**Restore using psql**

```bash
docker exec -i pg_container_name /bin/bash -c "PGPASSWORD=pg_password psql --username pg_username database_name" < /path/on/your/machine/dump.sql
```