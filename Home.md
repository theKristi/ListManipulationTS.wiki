# The Problem
Honestly, I'm tired of hacking [DataTables](https://datatables.net/) to do something different every other day. So, it's time for a new solution. This library should have most of the features of DataTables but will be view declarative. DataTables just assumes things about how your tables should look out of the box. It's true you can [create themes](https://datatables.net/manual/styling/theme-creator) but this feels hacky and unnecessary. Also I don't like how it just adds elements to the view without anything in my mark up telling it it should. You should be declaring things in your view engine where they belong. 

<b>The second big problem</b> I ran into with this is when DataTables is parsing a large data set it blocks the stack, and freezes the browser. It's ridiculously annoying. That's my stack, stop blocking my stack.

<b>The third problem</b> was to split searching over columns. I had a table which I needed to filter the first column by a select list, and the next 3 by a general omni-searchbar(the customer wants highlighting on these 3 columns) and the last by a second select list. I never found a good way to do this with DataTables so I hacked it. I made it work, for the most part. The highlight still goes over all the columns but meh.

Also, can I take a minute to talk about that <b>God-forsaken config object</b> that everyone wants to embed in their markup. Making it impossible to find with front-end dev tools. Gah. Stop.      

# The Solution
I want to create a library which addresses these problems, and makes it easier for developers to build on. I also think it should have a limited dependency on jquery(if possible). I want to make it as modular and scale-able to different versions of javascript to make it as cross-browser as possible. This means we will be using TypeScript.
## The Modules
Right now I have a concept for 3 Modules.
### TableView
This will be the driver of sorts. It will include a dependency on an underlying data structure <b>List</b> with optional dependencies on the other modules(<b>Pager</b>, <b>TableParser</b>). This Modules' main responsibility will be removing and appending stuff to the DOM. It will also set up and raise events for developers to grab on to when certain things occur(i.e. Sort, Search, row Click).
### Pager
This will handle the paging functionality. 
### List
This is the data structure on which the other modules depend. It will have functionality to ensure type safety for possible run-time created objects(via <b>TableParser</b>). Also, Sort, Search, and AddRange functionality.
### TableParser
At this point, I've already coded a version of this module. It accepts an HTMLTable with a traditional "`<thead></thead><tbody></tbody>`" mark up and parses it into an array of javascript objects, the properties of these objects are defined by what's in the table `<thead>`. For instance, if a table's `<thead>` has "First Name" and "Last Name". Then the objects created have "FirstName" and "LastName" properties. I remove the spaces for ease of use. The objects created also include an <b>html</b> property which holds the html of the row it parsed so it can be added to the DOM later.
#### Async functionality
As I mentioned earlier, [DataTables](https://datatables.net/) blocks the stack while it creates its' object. That can take a while depending on the size of the table. My parser actually runs without blocking. It accepts a threshold which is the number of rows that should be parsed at a time. Then it chunks out the collection of rows based on the threshold and makes a Promise object for each chunk. It will then await the promise and call a passed in callback when the promise is resolved.
I had to include a polyfill Promise Library ([bluebird](http://bluebirdjs.com)) to get this to work in IE11. 
## View Declaration
I mentioned in my problem statement that I think things should be declared in the view as much as possible. The question is: how? How should we declare our view so that its clear to everyone what this thing is trying to do. The answer is: data-attributes. So say you want to have a table parsed out so that it can add sorting functionality when the user clicks on certain columns(or all). The plan is, you give your table markup the data-attribute "data-list-manipulate" with value "sort". Then you give your `<th>` a `data-sort` attribute. 
So your table mark-up might look something like:
 
```html
     <table id='myTable' data-list-manipulate='sort'>
      <thead>
       <th data-sort>Some Column To Sort</th>
       <th>Some Column Without Sort</th>
      </thead>
      ...
     </table>
```
Now say you want to add icons to tell the user that column can be sorted. or that it is sorted in ascending or descending order. You would add a span(or div) to your `<th>` with the classes defined in data attributes like so:
```html
     <table id='myTable' data-list-manipulate='sort'>
      <thead>
       <th data-sort>Some Column To Sort<span data-icon-default='someDefaultIconCSSClass' data-toggle='descendingIcon 
             acsendingIcon'></span></th>
       <th>Some Column Without Sort</th>
      </thead>
      ...
     </table>
```

