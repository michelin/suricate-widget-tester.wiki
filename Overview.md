The widget tester allows developers to test the following points of a widget. It has multiple advantages:

- Fast and easy to set up and use
- Make the development and the testing of the widgets easier and faster
- Fully independent from Suricate. No Suricate instance is needed. Widgets do not have to be tested directly from Suricate anymore.

## 📜 The JavaScript execution 

The widget tester will execute the JavaScript part of a widget with Nashorn, so it is possible to check that:

- The calls to the REST APIs provide the expected responses
- The HTTP responses processing work as expected
- The injected widget/category parameters work as expected
- The variable returned by the _run_ method has the expected format and contains all the required data
- The syntax of the _script.js_ file is correct

## 🔩 The widget parameters

The widget tester has a simplistic user interface that reads the _params.yml_ file of the widget, display the widget/category parameters and asks for the developer to fill them if necessary.

The filled parameters are injected during the widget execution, so it can be possible to test they are working as expected.

## 📄 The display

After the JavaScript execution, the _content.html_ file and the computed data are compiled with Mustache. The widget is displayed directly in the interface, so it can be possible to see what the widget looks like.

If libraries are defined in the _description.yml_ file, they are picked up from the _libraries_ folder and injected in the DOM, so they can be available for the widget.