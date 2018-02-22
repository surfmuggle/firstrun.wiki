# Static Site Samples

> This was taken from https://github.com/remotesynth/Static-Site-Samples to see if i can reproduce render errors.

This markdown reproduces an error in rendering: 

* a list
* followed immediatley by an image
* followed by 

![sample project](https://raw.githubusercontent.com/remotesynth/Static-Site-Samples/master/sample-project.png)

## Level-2-Headline after image is not rendered as headline

The headlines above is broken i assume due to the fact that an image is directly following a list. 