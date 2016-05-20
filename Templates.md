# Templates on EXI

In order to make data accessible from ISPyB to EXI and/or other clients a json file is used to describe the data that should be displayed.
This data may be a summary page, a report or a output from an analysis tool.

It defines several types that exi will use to display the items accordingly. A type may contain one or more properties.

## Types

### Images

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