## Release 2.0 Plans

#### Flyout positioned through CSS
The major plan is to move from a requiring JavaScript positioning to positioning the flyout through CSS. Positioning with CSS instead of JavaScript provides the following benefits:
* When the content within the flyout changes the flyout would not need to be repositioned. As the flyout is anchored by relatively.
  * Content changes are common and often hard to detect without additional watches. As it can occur when translation values load late or 2-way binding values change.

This will not remove the need to be able to position with JavaScript but should greatly minimize it