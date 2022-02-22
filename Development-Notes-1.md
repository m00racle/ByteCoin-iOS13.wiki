# Development Notes
The objective of this app is to be Bitcoin price ticker. 
The app will give you the latest Bitcoin prices in all the popular, traded currencies.

## Challenges
In this project we will focus on two things:

1. make connection to the API using URLSession and make HTTP requews 
1. Decode JSON response from the API

# 165. UIPickerView
UIPicker is the scroll wheel that shows all the available currencies that we can query the API for a Bitcoin price. 
Here is [Apple Developer documentation on UIPickerView](https://developer.apple.com/documentation/uikit/uipickerview). 

This part is just to connect the UIPickerView object from the storyboard to the UIViewController class. To this part I guess nothing can be used as test.
Here is the image example on the UIPickerView:

![UIPickerView example](./images/UIPickerView_example.png)

I think at this part I will just make this part with no test just yet. 
Maybe later on I can just add UI test later on for how the UIPickerViwe should behave.


In order to the UIPicker to work I need to feed data to it. 
I guess this is the main challenge for this part.

I think it will also involving delegates to designate that the data is finished loaded and ready to be rendered to the UI.