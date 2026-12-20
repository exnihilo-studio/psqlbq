# PostgreSQL Alloy to BigQuery Export

This data product is dedicated to exporting PostgreSQL Alloy data to BigQuery for analysis and reporting.

This data product replicates tables of a database running on GCP to BigQuery, continuously
(change data capture with Datastream). Genesis created the project, this repository, the
BigQuery dataset and the Secret Manager secret for the database password. The replication is
not started yet: follow the steps below.

Only the tables listed in `data_product_definition.yml` leave the source database, and for a table that lists
its `columns`, only those columns. A table without `columns` is replicated with all its columns,
including the ones added to it later.
Datastream names each BigQuery table `<schema>_<table>` (for MySQL, `<database>_<table>`).

## dev

- Source: alloydb at `10.25.208.2:5432`, connectivity `psc`
- Password secret: `test-alloydb-dev-password` in project `gn-psqlbq-dev-ens`
- BigQuery dataset: `gn-dev-dwh-ens.dev_psqlbq`
- Tables:
  - `public.orders` (all columns) -> `gn-dev-dwh-ens.dev_psqlbq.public_orders`

### 1. Prepare the source database

- Turn on logical decoding: set the instance flag `alloydb.logical_decoding` to `on`. This
  restarts the instance.
- Run the SQL below (it creates the replication user and the publication, then the replication slot; the slot
  needs a role with `REPLICATION`, see the comments in the SQL).

```sql
-- Connected to database postgres, as a user that owns the tables.
-- Step 1: the user, the grants and the publication.
CREATE USER postgres WITH REPLICATION LOGIN PASSWORD '<the value you store in the Secret Manager secret>';
-- If the line above is refused (the role you are connected as lacks CREATEROLE or
-- REPLICATION), run CREATE USER without WITH REPLICATION, then, as a member of
-- alloydbsuperuser (for example the default postgres user):
--   ALTER USER postgres WITH REPLICATION;
GRANT USAGE ON SCHEMA public TO postgres;
GRANT SELECT ON public.orders TO postgres;
CREATE PUBLICATION datastream_pub FOR TABLE public.orders;
-- Step 2: the replication slot. Creating a slot needs the REPLICATION attribute,
-- which the table owner usually lacks. Run it connected as the replication user,
-- postgres (or any role with REPLICATION):
SELECT pg_create_logical_replication_slot('datastream_slot', 'pgoutput');
-- Tables without a primary key only (updates and deletes need the whole row):
-- ALTER TABLE public.orders REPLICA IDENTITY FULL;
```

### 2. Let Datastream reach the database

Genesis created a Datastream private connection that attaches to the network attachment
`projects/alloydb-test-project-517616/regions/europe-west4/networkAttachments/datastream-psc` (a Private Service Connect interface). Datastream reaches
`10.25.208.2` from the subnet of that attachment, so:

- `10.25.208.2` must be the Private Service Connect endpoint (IP address or DNS name) of
  the AlloyDB instance, which must have been created with Private Service Connect enabled.
- The network attachment must accept Datastream's project. Unless its connection preference is
  automatic, add it to the producer accept list: `gcloud datastream private-connections create
  ... --validate-only` prints the project to add, then `gcloud compute network-attachments update
  <name> --region europe-west4 --producer-accept-list=<project>`.
- Nothing may block traffic from the attachment's subnet to `10.25.208.2` on port
  `5432`: no egress deny rule and no firewall policy that denies it. A VPC ingress
  rule is not needed for a Private Service Connect endpoint.

### 3. Store the password

Genesis cannot do this for you: the password is never in a config file.

```sh
printf '%s' '<password of postgres>' | gcloud secrets versions add test-alloydb-dev-password --project gn-psqlbq-dev-ens --data-file=-
```

### 4. Start the replication

1. Set `create_streams: true` in `data_product_definition.yml` and commit it.
2. Run the *provision_resources* workflow: a push to a branch provisions `dev`, a tag
   provisions `prod`.

Datastream validates the connection when the stream is created, so a missing flag, grant or
firewall rule fails the workflow with a message naming it. Fix it and run the workflow again.
The first copy of the tables (backfill) can take a while; follow the stream in the Datastream
page of project `gn-psqlbq-dev-ens`.

## prod

No source targets `prod`: nothing is replicated there. Add a source with
`environment: prod` to the `create_data_product` config to change that.

## Good to know

- **Write mode `merge`**: each BigQuery table holds the current state of the source table. Tables need a primary key, and if a table lists its `columns`, they must include it.
- **PostgreSQL / AlloyDB**: a stream that is paused or failing keeps the replication slot open, and
  PostgreSQL keeps the write-ahead log for it: the database disk can fill up. Watch the stream
  and drop the slot (`pg_drop_replication_slot`) if you stop the replication for good.
- **Add or change a table**: edit `tables` in `data_product_definition.yml`, extend the grants and the
  publication on the source, and run the workflow. Datastream may ask for the stream to be
  paused before it accepts a change of the tables.
- Re-copying one table is done in the Datastream page (*Backfill*), not by this repository.

`data_product_definition.yml` is yours to edit. Connection details and tables live there.
