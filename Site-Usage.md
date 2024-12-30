Here's the link to the [Live Demo.](https://moodleassistant.azurewebsites.net/) Below you can find a brief tutorial about the tool.

### Usage ###

To generate your questions, you need two files:
* a **template question**, written with the Moodle XML format (you can write the question from scratch, or write it in Moodle an then export it)
* a **CSV file**.

The template question must contain **parameters**. There are different type of parameters:

Type | Format
------------- | -------------
Basic parameter (string) | <code>[\*[[parameter]]*]</code>
Dowloadable file parameter (MS Word, Excel...) | <code>[\*[[FILE-parameter]]*]</code>
Image parameter | <code>[\*[[IMAGE-parameter]]*]</code>

The CSV file must contain the **values** for the parameters. The first row of the CSV file must contain the name of the parameters.

You can find more informations about the two files at the [Tutorial page](https://moodleassistant.azurewebsites.net/Tutorial) of the demo.