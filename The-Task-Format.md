
Pipelines works on a modified [todo.txt](https://github.com/todotxt/todo.txt) format. We've made some additions and changes to provide more structure to the sales process and align better with modern contexts of certain symbols.

## The Format
Here's what a single line looks like:
> x (B) 2019-05-14 2019-05-05 | send ~email to 

## Tags
### In todo.txt
The original todo.txt rule set includes the following unstructured tags:

Name  | Tag  | Use
:---- | :--- | :---
project | + | categorizing your task
context | @ | where you perform your task (i.e. phone or office)
other | key:value | custom defined tags depending on the todo.txt reader

### In pipelines
The pipelines rule set includes the same unstructured tags as todo.txt, only renamed and with symbols more aligned with modern usage. Three additional tags have also been added, although there are strings attached to their usage (see each tag's respective wiki page)

Name | Tag  | Use
:--- | :--- | :---
hashtag | # | categorizing your task
context | ~ | where you perform your task (i.e. phone or office)
people | @ | who are your performing this task for or with, see people
projects | ^ | more analogous to opportunity, see projects
notes | ''' | notes or text longer than allowed in task title

The following key:value tags are also supported to support interactivity with crm systems:

key  | meaning
:--- | :------
lead / ld | lead number
opportunity / opp / op | opportunity number 
quote / qt | quote number
order / or | order number
po | purchase order number
due | due date (year-month-day format)



