###Convert JSON to newline-delimited format

`jq -c '' entry.json > entry.ndjson`

###Note

Should use blockstack or keybase id: 

`mcclient query -n "blockstack:user.id" "SELECT * FROM entries.* WHERE wki = memex.global/users/<userid>/entries/1"`

###Publish JSON

`mcclient publish --idSelector 'id' memex.users.<userid>.entries entry.ndjson`

###Query for entry

`mcclient query 'SELECT * FROM memex.users.<userid>.entries.* WHERE wki = memex.global/users/<userid>/entries/1'`

###Count entries

`mcclient query 'SELECT MAX(counter) FROM memex.users.<userid>.entries'`