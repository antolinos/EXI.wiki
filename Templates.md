# Templates on EXI

In order to make data accessible from ISPyB to EXI and/or other clients a _JSON file_ is used to describe which data should be displayed. **_JSON file_ doesn't describe how data will be displayed**.
The content of the _JSON file _could be a summary page, a report or a output from an analysis tool.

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