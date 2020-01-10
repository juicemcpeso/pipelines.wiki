The following tables include the proposed schema for the actions table/relation. In the relation, these would all be in a single row, but they have been split up for clarity.


# Information module

-- | status | type | contact ID | account ID | title | notes
---|--------|------|------------|------------|-------|------
**example** | open | quote | C12345678 | PENX | Longboard for Mike | Mike is looking for a new, pink longboard with a 15% discount
**mandatory** | yes | yes | yes* | yes* | yes | |
**text entry** | o/x | ~ | @ | & | | ''' notes '''
**options** | open; closed | configurable | Any contact ID | Any account ID | Any characters, presumably some limit | Any characters, presumably some limit
**description** | Is the action completed? | What type of action is this? | Unique ID that will populate the contact name in the UI | Unique ID that will populate the account name in the UI | What is the action? | Extended notes on the action

*an action must be tied to a contact or a company

# Categorizing module

-- | priority | situation | next action | project ID | area | initiative | tag
---|----------|-----------|-------------|------------|------|------------|----
**example** | 3 | waiting | True | p20190515SWAG007 | sell | board-blitz | #longboard #pink
**mandatory** | | | | | | |
**text entry** | (3) | {waiting} | | +p20190515swag007 | ^sell | *board-blitz | #longboard
**options** | 0-99 | waiting; pending; someday; in progress | True or False |any project ID | any area (configurable) | any initiative | any characters, set length, no spaces
**description** | How important is this? | Mechanism for handing actions that can't be completed right now | Is this the next action to move a project forward? | Relating actions to a project | Categorizing actions into their focus areas | Categorizing actions into initiatives | Whatever it is people use hashtags for #yolo

# CRM integration module
Tagging system to link information in pipelines with information from a CRM. In the future, this will also allow interfacing with downloaded order and quote data.

-- | lead number | opportunity number | quote number | order number
---|-------------|--------------------|--------------|-------------
**example** | 1015614 | 3001231562 | 3115000 | 309215322
**mandatory** | | | |
**text entry** | lead:1015614 | opp:3001231562 | quote:3115000 | order:309215322
**options** | numbers | numbers | numbers | numbers

# Admin module
All of the back end information

-- | action ID | closed date | open date | start date | due date
---|-----------|-------------|-----------|------------|---------
**example** | a20191005PENX007 | | 2019-10-05 14:16 | 2019-10-11 | 2019-11-16
**mandatory** | yes | yes* | yes | | 
**text entry** | a + open date + company code + sequential three digit number starting at 000 | date/time immediately to right of o/x if two date/times| date/time immediately to right of closed date, or only one | start:2019-10-11 | due:2019-11-16
**options** | specified ID format | 24 hour date/time | 24 hour date/time | yyyy-mm-dd date | yyyy-mm-dd date
**description** | unique identifier for each action | when was action closed? | when was the action opened | when do you want to start working on the action? | when is the action due?

*required if status is closed

# Future modules
- change log and the ability to see status changes
- subtasking