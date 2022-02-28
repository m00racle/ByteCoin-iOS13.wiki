## Intro
here is the link to the [course session](https://www.udemy.com/course/ios-13-app-development-bootcamp/learn/lecture/16253864?start=1#overview)
## What is UIPickerDataSource
source: [UIPickerView](https://developer.apple.com/documentation/uikit/uipickerview)
> A picker view displays one or more wheels that the user manipulates to select items. Each wheel—known as a component—has a series of indexed rows representing the selectable items. Each row displays a string or view so that the user can identify the item on that row. Users select items by rotating the wheels to the desired values, which align with a selection indicator.

This is the class that define the UIPickerView component in the View. It is a rolling options which allows user to pick one from many options available. Which means I need to provide the data of what options available for the user to pick. This is where UIPickerDataSource protocol coming.

### Providing the Picker Data
> var dataSource: UIPickerViewDataSource?

The data source for the picker view. This need to be defined after the **viewDidLoad**!

### protocol UIPickerViewDataSource
> The UIPickerViewDataSource protocol must be adopted by an object that mediates between a UIPickerView object and your application’s data model for that picker view. The data source provides the picker view with the number of components, and the number of rows in each component, for displaying the picker view data. Both methods in this protocol are required.

source:[UIPickerViewDataSource protocol](https://developer.apple.com/documentation/uikit/uipickerviewdatasource) :
> The UIPickerViewDataSource protocol must be adopted by an object that mediates between a UIPickerView object and your application’s data model for that picker view. The data source provides the picker view with the number of components, and the number of rows in each component, for displaying the picker view data. Both methods in this protocol are required.

## The Code Updates
Here are [the whole added code in the GitHub repo](https://github.com/m00racle/ByteCoin-iOS13/commit/6c1c2e82a5d0dffc690ae4b585bae251a6cd02da).

So far I just following the steps in the [course session](https://www.udemy.com/course/ios-13-app-development-bootcamp/learn/lecture/16253864?start=1#overview), thus I think the whole explanation can be read on there.

## Next To Do
go to [this project card](https://github.com/m00racle/ByteCoin-iOS13/projects/1#card-78329841).

Then for the challenge go to this [cahllenge project card](https://github.com/m00racle/ByteCoin-iOS13/projects/1#card-78330424)