# Hierarchy
The hierarchy of pipelines is focused around individual **actions**, single items that can be completed. When something requires multiple actions to be completed, it is a **project**.

The next level up is **area**, which allows the user to categorize all of their tasks of a certain focus, such as finding new customer or marketing. Finally, the top level pipelines supports is **initiatives**, campaigns or other movements that will require actions in many different areas.

# Relations/Tables
Information in the pipelines database is stored across a number of relations/tables.

name | description | source
-----|-------------|-------
actions | individual tasks | user created
projects | groups of tasks | user created
areas | classifications of job activities to promote focus | user created
initiatives | campaigns and cross-area movements, often from upper management | user created
contacts | the people tasks are focused around | user curated/imported
accounts | where contacts work | user curated/imported
orders | products contacts have purchased | imported
quotes | lists of products sent to contacts as a quote | user entered/imported