# Text-to-Speech Converter

> A vanilla JavaScript Text-to-Speech Converter that transforms written text into spoken audio using the browser's built-in Web Speech API with dynamic voice selection.

---

## Demo

---

## Tech Stack

| Technology       | Usage                                 |
| ---------------- | ------------------------------------- |
| HTML5            | Application structure                 |
| CSS3             | User interface styling                |
| JavaScript (ES6) | Application logic and event handling  |
| Web Speech API   | Speech synthesis and voice management |

---

## Features

- Convert typed text into speech
- Dynamically load all available system voices
- Choose different voices before playback
- One-click speech generation
- Fully client-side application
- No external libraries or frameworks
- Responsive foundation for further improvements

---

## Project Structure

```text
text-to-speech-converter/
├── index.html
├── style.css
└── script.js
```

---

## How It Works

1. Create a `SpeechSynthesisUtterance` object.
2. Wait for the browser to load available voices.
3. Populate the `<select>` element with every voice.
4. Allow the user to choose a preferred voice.
5. Read the textarea content.
6. Call `speechSynthesis.speak()` to convert the text into speech.

---

## Core JavaScript Concepts

### Web Speech API

The browser provides speech synthesis without requiring external services.

```javascript
const speech = new SpeechSynthesisUtterance();
```

---

### Dynamic Voice Loading

Available voices are loaded asynchronously.

```javascript
window.speechSynthesis.onvoiceschanged;
```

This ensures the voice list is populated only after the browser finishes loading it.

---

### Speech Synthesis

Speaking text requires only one method.

```javascript
window.speechSynthesis.speak(speech);
```

---

### Event Handling

JavaScript listens for:

- Voice selection changes
- Button clicks
- Browser voice availability

to keep the application interactive.

---

## What I Learned

- How the Web Speech API enables speech synthesis directly in the browser
- Why browser voices load asynchronously
- How to dynamically populate `<select>` options
- How browser APIs can replace external services for certain features
- How event-driven programming improves user interaction

---

## License

MIT
