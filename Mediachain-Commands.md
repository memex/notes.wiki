###Convert JSON to newline-delimited format

`jq -c '' entry.json > entry.ndjson`

###Publish JSON

`mcclient publish --idSelector 'id' memex.users.<userid>.entries entry.ndjson`

###Query for entry

`mcclient query 'SELECT * FROM memex.users.<userid>.entries.* WHERE wki = memex.global/users/<userid>/entries/1'`


###Count entries

`mcclient query 'SELECT MAX(counter) FROM memex.users.<userid>.entries'`