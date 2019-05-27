Test was performed with the Sketch prototyping tool

For the usability test, I tested how the user creates a date in my app. The user goes through multiple screens and receives a question about the date on each screen. I paid attention to whether the user understands what the various input fields do. But also whether the input fields are designed in such a way that the user knows what to do with them.

During the testing there were 2 major design problems that prevented the user from knowing exactly what to do.

## Observation 1

At the first screen there was an input field that gives suggestions to the user. When a following input field appeared on screen 2.2 (see below), it was not clear to the user that this input field does **not** provide any suggestions.

![Date proposal 2 2](https://user-images.githubusercontent.com/45428822/58428498-fe3d5380-80a2-11e9-9cf4-b39e9223c5cb.png)

### conclusion observation 1

I think it is nice for the user to have this field also make suggestions. For this I will have to look for an API who could indicate all places in the Netherlands.


## Observation 2

On screen 4.1 (see below) 2 input fields can be seen. It is not necessary to fill in both fields to use the app. But the user got the impression during the test that this is the case. I continued to ask the user why he saw it this way. He indicated that they both appear and therefore it feels that it is necessary to fill them in.

![Date proposal 4 1](https://user-images.githubusercontent.com/45428822/58428606-570cec00-80a3-11e9-9dc4-878972ac8114.png)

### Conclusion observation 2

I want to solve this problem by not modifying the input fields. The adjustment that I will make is on the submit button. When the user indicates that he / she wants to select a time, I make sure that the button is not clickable (and make this visual). When the user has entered 1 field, the button changes and it is clickable. This must give the user sufficient input to know that he / she has filled in sufficiently.
