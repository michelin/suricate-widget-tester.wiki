The **widget tester** allows developers to test a widget before deploying it into a Suricate instance. It has multiple advantages:

- Fast and easy to set up and use
- Makes the development and the testing of the widgets easier and faster
- Offers an independant way to test widgets, instead of testing them by deploying them directly into a Suricate instance
- Fully independent from Suricate. It is not necessary to have a Suricate instance locally to works

It is able to test the following points.

## 📜 The JavaScript execution of a widget

The widget tester executes the JavaScript file of a widget. It is possible to check that:

- The calls to the REST APIs provide the expected responses
- The REST APIs responses processing work as expected
- The widget and category parameters work as expected
- The return of the _run_ method contains all the required data with the expected format
- The syntax of the _script.js_ file is correct

Basically, it ensures that the widget execution works, otherwise, it helps identify the issues.

## 🔩 The widget and category parameters

The widget tester is able to read the widget and category parameters and display them in the user interface. The user is free to fill them before they are injected in the JavaScript part for the widget execution.

It ensures that the parameters work as expected during the widget execution.

## 📄 The display

The widget tester displays directly the widget in the user interface so the user can see what the widget looks like. It is possible to check that:

- The widget rendering meets expectations
- The computed data is displayed as expected
- The resizing and the moving of the widget work as expected

If some JavaScript libraries are defined in the _description.yml_ file, they will be picked up from the _libraries_ folder and injected in the DOM, so they can be available for the widget.