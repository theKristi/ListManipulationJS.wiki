## Welcome to the ListManipulationJS wiki!

I originally started this library while working on an AS.NET MVC project that displayed tables of info to the user. We were originally doing all the sorting, searching, and paging server-side. But that was slow, and it seemed stupid to pass all the info back when javascript was more than capable of handling it. This was written in ES5.

## The Layout
ListManipulationjs will contain at least 2 files
### TableView.js
TableView is a class that contains a list and can be used to search, sort, select, or submit the rows of a given table
-TableView accepts an htmltable,and makes List then wires up appropriate events based on the tables data attributes

### ListManipulation.js
The backend which is responsible for doing the heavy lifting of sorting/searching a List.
   #### The Constructor
   The Constructor accepts an array of Javascript objects as a parameter which will represent the list. It defines private functions setList(list) and getList 