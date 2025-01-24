Here's the link to the [Live Demo.](https://moodleassistant.azurewebsites.net/) Below you can find a brief tutorial about the tool.

### Usage ###

To generate your questions, you need two files:
* a **template question**, written with the Moodle XML format (you can write the question from scratch, or write it in Moodle an then export it. Make sure not to check the "Write category to file" option before exporting your question.)
* a **CSV file**.

The template question must contain **parameters**. There are different type of parameters:

Type | Format
------------- | -------------
Basic parameter (string) | <code>[\*[[parameter]]*]</code>
Dowloadable file parameter (MS Word, Excel...) | <code>[\*[[FILE-parameter]]*]</code>
Image parameter | <code>[\*[[IMAGE-parameter]]*]</code>

The CSV file must contain the **values** for the parameters. The first row of the CSV file must contain the name of the parameters.

You can find more informations about the two files at the [Tutorial page](https://moodleassistant.azurewebsites.net/Tutorial) of the demo.

- - -
If you need to test the output of the tool, you can use the [Moodle Sandbox](https://sandbox.moodledemo.net/) and try to import your questions.
- [How to import questions in Moodle](https://docs.moodle.org/403/en/Import_questions#How_do_you_create_XML_files_to_enable_import_of_images?)