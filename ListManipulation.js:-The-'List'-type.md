# The Overview
As stated on the home page, This file is responsible for sorting and searching a List. The List is represented in code as an array of JavaScript objects. This is so we can leverage the built in array.sort() and array.filter() functionality.
## The Constructor
The Constructor accepts an array of Javascript objects as a parameter which will represent the list. The list itself is a var inside the constructor. This means that it is private. The Constructor defines functions setList(list) and getList() to facilitate the list's accessibility. This way we can ensure the validity of any list before it is set in our object.
## Prototype Functions
- <b>createFromHtml(tableSelected)</b>
- <b>sort(sublist, attributeName, asc)</b>
- <b>search(target, attributes,sublist, filterFunction)</b>
- <b>toPages(entriesPerPage, sublist)</b>
- <b>isListValid(list)</b>
- <b>getValidationErrors(list)</b>
- <b>emptyOject(headers)</b>
- <b>getAttributesFromHtml(headerRow)</b>
- <b>compare(attributeName)</b>
- <b>convertToType(toConvert, type)</b>