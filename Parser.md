JSON parser is used to parse basiscore's input JSON objects into a python list of flat dictionaries which developers can easily access to data. 

1. Import Parser from bclib

```from bclib import parser```

2. Creat your object:

```my_object = parser.ParseAnswer(json_object)```

Now parser is ready to use, let's check examples. You can copy the examples and print them on your machine:

1. Get all data inside your JSON object:
 
```my_object.get_actions()```

2. Get data using prpId. prpId can pass to the Parser as integer or a list of integer:

```my_object.get_actions(prp_id=12345)```
```my_object.get_actions(prp_id=[12345, 1000])```


