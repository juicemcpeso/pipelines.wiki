The following tables include the proposed schema for the actions table/relation. In the relation, these would all be in a single row, but they have been split up for clarity.


**Information module**

-- | status | type | contact ID | account ID | title | notes
-------|--------|------|------------|------------|-------|------
**example** | open | quote | C12345678 | CRS | Longboard for Mike | Mike is looking for a new, pink longboard with a 15% discount
**mandatory** | yes | yes | yes* | yes* | yes | |
**text entry** | o/x | ~ | @ | & | | ''' notes '''

*an action must be tied to a contact or a company
