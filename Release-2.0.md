## Release 2.0 Plans

The major plan is to move from a requiring JavaScript positioning to positioning the flyout through CSS. Positioning with CSS instead of JavaScript has the following benefits.
* The flyout will not need to be repositioned if the containing content changes. Considering the flyout could have dynamic content such as 2-way bound content.

This will not remove the need to be able to position with JavaScript but should greatly minimize it