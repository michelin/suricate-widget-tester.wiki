## 📜 Requirements

To run the released archives of the widget tester, you need to have:

* Java 8. You can download the AdoptOpenJDK distribution [here](https://adoptopenjdk.net/).
* The latest released archive of the widget tester. You can download it [here](https://github.com/michelin/suricate-widget-tester/releases/latest).
* A widgets repository that respects the repository architecture defined [here](https://github.com/michelin/suricate-widgets/wiki/Widgets-repository-architecture).

## 💨 Quick launch

The widget tester is released as a JAR archive containing the both Front-End and Back-End parts, so it is possible to run the whole application in just one time.

```bash
java -jar suricate-widget-tester.jar
```

The application is accessible on http://localhost:8085/.

## 📕 Instruction manual

### How to use

1. In the widget path input field, insert the path of the widget to test. The widget and category parameters should be automatically loaded into the interface.
2. Fill the required parameters

> It is possible to provides to the widget the result of a previous execution. This is not mandatory, but useful if it is necessary to compute data against a previous execution.

3. Run the widget. After a few seconds, the widget should be displayed in the interface and can be moved and resized.

### Tips & tricks

1. The **reload** button refreshes the widget and category parameters. It does not erase the given values.

2. If something is working wrong, check the logs of the application. Some errors are also directly displayed in the interface.