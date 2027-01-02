# Chat widget

A floating chat window for a website, built with plain HTML, CSS and JavaScript in a single file.

![Chat window open with a short conversation](screenshot.jpg)

## What it does

- Opens and closes from a button in the corner of the page
- Sends messages with the button or the Enter key, and scrolls to the newest one
- Adds emoji from a picker
- Fits small screens

The replies are simple rules written in JavaScript, not AI. They recognise greetings, thanks and requests for help. The paperclip opens a file picker, but files aren't sent anywhere yet.

For a version with real AI replies and bookings, try my [AI receptionist demo](https://reception.kryonworks.com).

## Run it

Download the project and open `index.html` in a browser. You'll need an internet connection for the icons and the emoji picker.

To change the replies, edit `getBotResponse()` near the end of `index.html`.
