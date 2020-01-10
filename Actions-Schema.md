The following tables include the proposed schema for the actions table/relation. In the relation, these would all be in a single row, but they have been split up for clarity.


# Information module

-- | status | type | contact ID | account ID | title | notes
---|--------|------|------------|------------|-------|------
**example** | open | quote | C12345678 | CRS | Longboard for Mike | Mike is looking for a new, pink longboard with a 15% discount
**mandatory** | yes | yes | yes* | yes* | yes | |
**text entry** | o/x | ~ | @ | & | | ''' notes '''
**options** | open; closed | configurable | Any contact ID | Any account ID | Any characters, presumably some limit | Any characters, presumably some limit
**description** | Is the action completed? | What type of action is this? | Unique ID that will populate the contact name in the UI | Unique ID that will populate the account name in the UI | What is the action? | Extended notes on the action

*an action must be tied to a contact or a company

# Categorizing Module

-- | priority | situation | project ID | area | initiative | tag
---|----------|-----------|------------|------|------------|----
**example** | 3 | waiting | 20190515SWAG0007 | sell | board-blitz | #longboard #pink
**mandatory** | | | | | |
**text entry** | (3) | {waiting} | +20190515swag0007 | ^sell | *board-blitz | #longboard
**options** | 0-99 | waiting; pending; someday; in progress | any project ID | any area (configurable) | any initiative | any characters, set length, no spaces
**description** | How important is this? | Mechanism for handing tasks that can't be completed right now | Relating tasks to a project | Categorizing tasks into their focus areas | Categorizing tasks into initiatives | Whatever it is people use hashtags for #yolo

# CRM integration Module
Tagging system to link information in pipelines with information from a CRM. In the future, this will also allow interfacing with downloaded order and quote data.

-- | lead number | opportunity number | quote number | order number
---|-------------|--------------------|--------------|-------------
**example** | 1015614 | 3001231562 | 3115000 | 309215322
**mandatory** | | | |
**text entry** | lead:1015614 | opp:3001231562 | quote:3115000 | order:309215322
**options** | numbers | numbers | numbers | numbers



