# Templates on EXI

In order to make data accessible from ISPyB to EXI and/or other clients a _JSON file_ is used to describe which data should be displayed. **_JSON file_ doesn't describe how data will be displayed**.
The content of the _JSON file _could be a summary page, a report or a output from an analysis tool.

It defines several types that exi will use to display the items accordingly. A type may contain one or more properties.

## Types

### Images

Images are contained by using base64 encoding in the value attribute. xsize and ysize are the recommended sizes the image to be displayed.

Example:
```
{

   "type": "images",
   "items": [
      {
         "suffix": "png",
         "title": "Results",
         "type": "image",
         "value": "iVBORw0KGgoAAAANSUhEU....",
         "xsize": 512,
         "ysize": 156.3077
      }
   ]
}
```


### Tables

Example:
```
{

   "type": "table",
   "title" : "All positions",
   "columns": ["column1","column2","column3","column4","column5"]
   "data": [ [1,2,3,4,5], ["5,4,3,2,1"]]
}
```

### Info


Example:
```
{

   "type": "info",
   "value" : "Signal 2: Labelit distl spotfinder total integrated intensity."
}
```