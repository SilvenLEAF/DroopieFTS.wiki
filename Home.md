# Droopie DB
### 13th March 2022
***Manash Sarma***
```sql
CREATE TABLE hris.files
(
    file_id bigserial NOT NULL,
    dropbox_file_id character varying NOT NULL,
    file_name character varying NOT NULL,
    file_path character varying NOT NULL,
    url character varying NOT NULL,
    dropbox_updated_at timestamp without time zone NOT NULL,
    visit_count bigint NOT NULL DEFAULT 0,
    content text,
    PRIMARY KEY (dropbox_file_id)
);

ALTER TABLE
  hris.files
ADD COLUMN
  content_fts tsvector generated always as (to_tsvector('english', content)) stored;
```