JSON parser is used to parse basiscore's input JSON objects into a python list of flat dictionaries which developers can easily access to data. 

Import Parser from bclib

     from bclib import parser

Creat your object:

     my_object = parser.ParseAnswer(json_object)

**Now parser is ready to use, let's check examples. You can copy the examples and print them on your machine:**

[Get all data](https://github.com/Manzoomeh/BasisCore.Server.Edge/wiki/Parser/get-all-data)

Get all data inside your JSON object:
 
    my_object.get_actions()

Get data using prpId. 

     my_object.get_actions(prp_id=12345)

prpId can also pass to the Parser as a list of integer:

     my_object.get_actions(prp_id=[12345, 1000])

Get data based on user's actions. Actions are EDITED, DELETEd and ADDED:
     
     my_object.get_actions(action=(parser.UserActionTypes.EDITED)

Actions can also pass to the Parser as a list:

     my_object.get_actions(action=[parser.UserActionTypes.DELETED, parser.UserActionTypes.ADDED]

Get data using prpId and user's actions:

     my_object.get_actions(prp_id=12344, action=parser.UserActionTypes.EDITED)

Both parameters can also pass as a list:

       my_object.get_actions(prp_id=[12344, 1000], action=parser.UserActionTypes.EDITED)

or 

     my_object.get_actions(prp_id=1007, action=[parser.UserActionTypes.EDITED, parser.UserActionTypes.DELETED])

and both are list:

     my_object.get_actions(prp_id=[1007, 1000] action=[parser.UserActionTypes.EDITED, parser.UserActionTypes.DELETED])

                 
There is and third parameters **part** which is the last parameter in the Parser. Part can be an integer or list of integers:

     my_object.get_actions(prp_id=[12345, 1000], part=1)
     my_object.get_actions(prp_id=[1007, 1000] action=[parser.UserActionTypes.EDITED, parser.UserActionTypes.DELETED], part=1)
     my_object.get_actions(action=[parser.UserActionTypes.EDITED, parser.UserActionTypes.ADDED], part=[1, 2]))    

In final case, we offer lambda functions:

    print('f', my_object.get_actions(predicate=lambda x: x.prp_id == 12345 or x.action == parser.UserActionTypes.DELETED))



