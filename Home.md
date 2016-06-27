Welcome to the advanced-viewport wiki!

**Options**

threshold  
The threshold for all four sides in px.

thresholdTop, thresholdBottom, thresholdLeft, thresholdRight:  
The threshold for the appropriste side. Overrides teh value of "threshold".

segmentation  
An array with two possible values:  
- topBottom: 50:50, 35px:30  
Specifies the size of the top and bottom viewport. If px is not given, the value is treated precental.  
- leftRight: 50:50, 35px:30  
Specifies the size of the left and right viewport. If px is not given, the value is treated precental.  

showViewports:  
Used for debugging. Could be false, all, top, bottom, left or right.

**Functions**

inViewport([bool returnPercentage = false])  
Returns true or false wether an element is in viewport or not. Ich the optional parameter "returnPercentage" is set to true, a percental value is returned instaed.

similar functions:  
inTopViewport()  
inBottomViewport()  
inLeftViewport()  
inRightViewport()  

These functions are just like "inViewport", but are validating teh appropriate area.

**Events**

inViewport  
notInViewport  
aboveViewport  
notAboveViewport  
belowViewport  
notBelowViewport  
leftOfViewport  
notLeftOfViewport  
rightOfViewport  
notRightOfViewport  
inTopViewport  
notInTopViewport  
inBottomViewport  
notInBottomViewport  
inLeftViewport  
notInLeftViewport  
inRightViewport  
notInRightViewport  