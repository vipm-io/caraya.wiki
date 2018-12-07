# What's New
## Easier to use Assert function
Now, there's a single PolyVI for Assert that shows a menu of available options. This can easily be quick-dropped as "Assert". And, for those who want to use the palettes, you can still find all the specific instances of Assert under the Assert Functions palette.

![image](https://user-images.githubusercontent.com/381432/49620640-b1d84d00-f976-11e8-8108-efeb37bd91c3.png)

## Custom test reports (e.g. JUnit)
Now, the Test Suite function allows you to pass in a custom Test Report class that allows you to format your test results any way you choose. And, we've even included a very simple JUnit test report, so you can see how this work. To create your own test report, goto the Tools Menu and select _Tools >> Caraya >> Create Test Report From Template..._  See [here](https://github.com/JKISoftware/Caraya/wiki/Defining-a-Test-Suite) for more details on how to create your own test report format.

![image](https://user-images.githubusercontent.com/381432/49620740-1b585b80-f977-11e8-8676-8bcf0f9f9381.png)

![image](https://user-images.githubusercontent.com/381432/49620781-42169200-f977-11e8-9399-2526b9ec6600.png)

## Run Caraya in a Deployed Executable (Built EXE)
Now, it's possible to include and run Caraya tests inside a deployed (built) executable (EXE) application. This opens up a lot of possibilities for testing functionality inside of deployed applications. See [here](https://github.com/JKISoftware/Caraya/wiki/Running-Caraya-Tests-in-a-Built-LabVIEW-Application-(EXE)) for more details.

## Equality Comparison by Value, Value and Type, or Type
Previously, the Equality Comparison was by Value and Type, which meant that (for example) comparing a U32 and I32 would fail, regardless if they had the same numeric value. Now, there are separate functions that allow comparing equality by Value, Value and Type, or Type.

![image](https://user-images.githubusercontent.com/381432/49620832-8013b600-f977-11e8-8033-765755f384a5.png)

## Almost Equal Comparison of Floating Points
Now, there's a function called Almost Equal, which allows specifying a tolerance (absolute or percentage) for equality comparisons. This is very helpful for some floating point comparisons.

![image](https://user-images.githubusercontent.com/381432/49620864-a46f9280-f977-11e8-96e9-e34bffa60012.png)

## Double clicking on Test Result Highlights Specific Assertion
Double clicking on a test result (in the UI) will highlight the specific Assert function for that test result. Previously, it simply opened the VI that contained the assertion, which could have multiple assert functions being called. This helps the developer hone in on which test failed, when navigating from the results UI.

![image](https://user-images.githubusercontent.com/381432/49621002-35df0480-f978-11e8-9f08-defd07df65d4.png)

## Minor Fixes
We've fixed some minor issues in the UI where sometimes an error dialog might occur.

# Details
* [Feature: #7] Adding support for JUnit-compatible XML file export
* [Feature: #11] Adding an "Assert Equal_Float" assertion to compare float representation within a certain precision
* [Feature: #14] Hook to inject an alternate "Export" format
* [Fix: #15] Running Caraya Assertions in EXE builds
* [Feature: #20] Double-click on test result in Test Manager GUI now points to the Assertion node if Text of label attached to assertion node matches the exact name of the test.
* [Fix: #24] Default report generation now fixes hierarchy of assertions
* [Feature: #25] Change of specification for Assert Equal to separate "Value" and "Value and Type" assertions
* [Feature: #26] Assertions are now grouped in a polymorphic VIfor palette menu.
* [Fix: #27] Double-clicking on empty space in the tree of the Test Manager UI no longer generates an error.
* [Fix: #28] Fixed the issue where opening a test VI after it had left memory would give an error.

# Contributors
Thanks to the community members for their issue reports, feature requests and/or code contributions for this release: 

* Christopher Field (@volks73)
* Stefan Droege (@StefanD986)
* Kosist (@kosist)
* Francois Normandin (@francois-normandin)
* Omar Mussa (@omarmussa)
* Jim Kring (@jimkring)
* OlivierLabo (@OlivierLabo)
* James Powell (@drjdpowell)
* Neil Pate (@neilpate)