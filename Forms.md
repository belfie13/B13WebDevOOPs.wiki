# Editing Forms
***
## HTML `form` element

The `form` element represents a collection of form-associated elements, some of which can represent editable values that can be submitted to a server for processing.

```
    <form action="" method="post">
    </form>
```
***
## HTML `label` element

The `label` element represents a caption in a user interface. The caption can be associated with a specific _form control_, known as the `label` element’s labeled control, either using the `for` attribute, or by putting the `form` control inside the `label` element itself.

```
    <label for="controlID">CAPTION: </label>
    <CONTROL name="controlID">
    <!-- OR -->
    <label for="controlID">CAPTION: <CONTROL name="controlID"></label>
```
***
## HTML `input` element

The `input` element represents a typed data field, usually with a `form` control to allow the user to edit the data.
The `type` attribute controls the data type of the element. It is an enumerated attribute. The data type is used to select the control to use for the input. Some data types allow either a text field or combo box control to be used, based on the absence or presence of a `list` attribute on the element. The following table lists the keywords and states for the attribute — the keywords in the left column map to the state, data type and control(s) in the cells on the same row.

* `Keyword` - **State** - Data type-Control type
* `hidden` - **Hidden** - An arbitrary string-n/a
* `text` - **Text** - Text with no line breaks-A text field or combo box
* `search` - **Search** - Text with no line breaks-Search field or combo box
* `tel` - **Telephone** - Text with no line breaks-A text field or combo box
* `url` - **URL** - An absolute URL-A text field or combo box
* `email` - **E-mail** - An e-mail address or list of e-mail addresses-A text field or combo box
* `password` - **Password** - Text with no line breaks (sensitive information)-A text field that obscures data entry
* `date` - **Date** - A date (year, month, day) with no time zone	A date control
* `month` - **Month** - A date consisting of a year and a month with no time zone	A month control
* `week` - **Week** - A date consisting of a week-year number and a week number with no time zone-A week control
* `time` - **Time** - A time (hour, minute, seconds, fractional seconds) with no time zone-A time control
* `datetime-local` - **Local Date and Time** - A date and time (year, month, day, hour, minute, second, fraction of a second) with no timezone offset-A date and time control
* `number` - **Number** - A numerical value-A text field or combo box or spinner control
* `range` - **Range** - A numerical value, with the extra semantic that the exact value is not important-A slider control or similar
* `color` - **Color** - An sRGB color with 8-bit red, green, and blue components-A color well
* `checkbox` - **Checkbox** - A set of zero or more values from a predefined list-A checkbox
* `radio` - **Radio Button** - An enumerated value-A radio button
* `file` - **File Upload** - Zero or more files each with a MIME type and optionally a file name-A label and a button
* `submit` - **Submit Button** - An enumerated value, with the extra semantic that it must be the last value selected and initiates form submission-A button
* `image` - **Image Button** - A coordinate, relative to a particular image’s size, with the extra semantic that it must be the last value selected and initiates form submission-Either a clickable image, or a button
* `reset` - **Reset Button** - n/a-A button
* `button` - **Button** - n/a-A button