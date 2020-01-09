Actions are the foundation of the Pipelines workflow. 

## The Format
The structure of text entry for actions in Pipelines is based off a modified [todo.txt](https://github.com/todotxt/todo.txt) format. We've made some additions and changes to provide more structure to the sales process and align better with modern contexts of certain symbols.

Here's what a single action looks like:
> x 2019-05-14 15:04 2019-04-05 08:15 | (B) send ~quote @mark-rowland regarding new #fish board ^MROW-d015 '''wants orange board, 6'6" long, no thrusters'''

#### x | thing status
Is this something that needs to be completed, is waiting on something else before it can be completed, or is completed? Indicate its status by using o - open, w - waiting, or x - complete.

#### 2019-05-14 15:04 | completion date
Date the thing was marked as completed.

#### 2019-04-05 08:15 | creation date
Date the thing was entered into pipelines.

#### (B) | priority
Optionally assign a priority to your thing using a capital letter in parentheses. A is the highest priority and Z is the lowest.

#### send ~quote @mark-rowland regarding new #fish board ^MROW-d015 | thing title
A brief description of what it is you have done or want to do. Use as many of the tags outlined in the "Tags" section below to make it easier to find your thing later.

#### '''wants orange board, 6'6" long, no thrusters''' | notes
Describe your thing or add further details using the notes block by surrounding it in triple apostrophes.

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

## Future (and current) considerations
- Should notes be indicated with block quotes (\>) instead of inline code (''') notation?
- How should the prioritization system be implemented?
- Support for subtasking



