# Introduction

As of 2015-09-15, the gtfs-archive uses flat-files and directories to track archived GTFS feeds. This is a sketch of a database layout which I plan to use instead.

# Feeds

```sql
create table feed_lists
( id SERIAL              -- surrogate key
, url text               -- where to find feed_list. 
                         -- remote if http://... or https://...
                         -- can be a local file if file://...
, description text       -- description of feed_list, for example "Oregon Public Feeds"
);      

create table feeds -- one for each entry of feed_lists
( feed_list integer
, import_time timestamptz   -- time feed_list was last fetched, which contained this feed
, feed_name text            -- copied from feed_list CSV
, feed_description text     --  as above
, gtfs_zip_url text         --  as above
, license_url text          --  as above
);