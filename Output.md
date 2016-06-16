# Output
## SQLite Schema
The reason for we_jrec is because by JSON'izing the entire event from the xml_string, it can now be queried from SQLite. This give you access to the entire record.

Table.Field | Description
--- | --- | ---
winevent.we_hash_id | A unique hash id of event contents
winevent.we_index | The pyevt or pyevtx record index
winevent.we_source | The source file where the record comes from
winevent.we_jrec | JSON object of the record itself (created from xml_string. *Can be queried using SQLite JSON extention)
winevent.eventfile_type | 'evt' or 'evtx'
winevent.computer_name | from (pyevtx\|pyevt).record.computer_name
winevent.event_category | from (pyevtx\|pyevt).record.event_category
winevent.event_identifier | from (pyevtx\|pyevt).record.event_identifier
winevent.event_identifier_qualifiers | from (pyevtx\|pyevt).record.event_identifier_qualifiers
winevent.event_level | from (pyevtx\|pyevt).record.event_level
winevent.identifier | from (pyevtx\|pyevt).record.identifier
winevent."offset" | from (pyevtx\|pyevt).record.offset
winevent.source_name | from (pyevtx\|pyevt).record.source_name
winevent.strings | from (pyevtx\|pyevt).record.strings (* This is stored as an array and can be queried using JSON querying)
winevent.user_security_identifier | from (pyevtx\|pyevt).record.user_security_identifier
winevent.creation_time | from (pyevtx\|pyevt).record.creation_time
winevent.written_time | from (pyevtx\|pyevt).record.written_time
winevent.xml_string | from (pyevtx\|pyevt).record.xml_string
winevent.data | from (pyevtx\|pyevt).record.data

## Elastic
Use Kibana to view your indexed records!