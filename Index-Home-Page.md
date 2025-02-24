_``_# Home Page
This is where most of our functions are contained as most of the functionality is located here.

## Permissions
The start of the file has permission request in order to manage the camera

## renderResultItem
Formatting for the result box, which formats the search results recieved into something our scrollview can use.

## renderHistory
This is the formatting for the history bar, located on the home page. currently not functional on the result page due to personal preference. 

## dualSearchMerge
This function converts and compares the results from the text search aswell as the image result, returning what exists in both lists.

## convertImageToBase64
this function converts a given image uri into base64 format to be utilized.

## searchBarcodeResult
When the camera scans a barcode, then this function will set the text to the scanned barcode and search it.

## takePicture
This function gets the current cameraview and captures the image, then it searches the image through ebay.

## searchImageResults
This function takes in a base64 image string, then sending it to be searched on ebay, also managing the loading icon.

## searchTextResults
This function calls the text variable, then sending it to be searched on ebay, also managing the loading icon.

## searchSold
sets the sold view to showcase sold items

## handleSearchOpen
Animation to open the search bar and modify modal variables

## handleSeardchClose
Animation to close the search bar and modify modal variables

## handleHistory
Logic to update the search history, setting it up to 10 values.

## handleSearch
If text exists this handles the text search

## getAvgPrice
Takes in a list of Ebay items and calculates the average based on the length and price.

```js
const getAvgPrice = (list: EbayItem[] | null): number => {
    if (list == null || list.length == 0) {
      return 0;
    } else {
      const total = list.reduce((sum, item) => sum + parseFloat(item.price.value), 0);
      const avg = total / list.length
      return parseFloat(avg.toFixed(2));
    }
  };
```

## return 
This is the formatting for all of the code, managing and calling functions in order to manage the home/index page