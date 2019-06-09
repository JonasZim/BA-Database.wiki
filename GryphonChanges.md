In Gryphon there a two changes that were done:

The first:
In the Header of the DataClasses are now two instead of one checkboxes where the first one is to use this DataClass also as an event class in Unicorn and the second is to register this DataClass in the database in form of creating a new table there. It is named 'Use as DB Type'. In the database of Gryphon there is a Boolean 'DBType' which is by default 'false' for every DataClass. By clicking the checkbox it is set to 'true'.

The second:
There are checkboxes right next to the delete button of each DataAttribute. These are to to choose for each DataAttribute separately of you wanna store it in the database. To achieve this a Boolean 'autoSave' is in the Gryphon database. This is only for the automatic save during a case instance.

There are currently no convenient features such as the checkbox on the attributes are ticked when you choose to use this DataClass as a DBType. And the attributes will not be stored in the database if the checkbox in the header is not ticked even if you ticked the ones from the attributes.

Here is a picture with the first checkbox in the header and a checkbox for each attribute.

[[/pictures/GryphonChange.png|alt=F02 - Delivery Microdepot]]

The branch of Gryphon with these changes is located here:
* [Gryphon](https://github.com/bptlab/gryphon/tree/190/db-integration)
