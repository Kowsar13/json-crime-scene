# JSON Crime Scene

**A browser-based JSON debugger that investigates malformed JSON, identifies likely syntax errors, and helps developers understand and fix them.**

[Live Demo](https://kowsar13.github.io/json-crime-scene/) · [GitHub Repository](https://github.com/kowsar13/json-crime-scene)

## Overview

JSON Crime Scene is a lightweight, browser-based debugging tool designed to make finding JSON syntax errors easier.

Paste your JSON, investigate the structure, and get diagnostic feedback about potential syntax problems. The tool also provides formatting and minification features for valid JSON.

Everything runs directly in your browser. No backend, API key, or installation is required.

## Features

- **JSON Validation:** Check whether JSON input is syntactically valid.
- **Error Detection:** Identify likely syntax errors and display diagnostic explanations.
- **Error Line Highlighting:** Highlight the suspected error location with line numbers.
- **JSON Formatting:** Convert valid JSON into readable, properly indented output.
- **JSON Minification:** Remove unnecessary whitespace to create compact JSON.
- **Copy to Clipboard:** Copy the processed JSON.
- **Download JSON:** Save the output as a `.json` file.
- **Sample Inputs:** Try built-in valid and malformed JSON examples.

## Screenshots

<!-- Add application screenshots here -->

## Technologies Used

- HTML5
- CSS3
- JavaScript
- JSON.parse() for JSON validation
- Browser Clipboard API
- Browser Blob API for file downloads

## How to Use

1. Open the [Live Demo](https://kowsar13.github.io/json-crime-scene/).
2. Paste your JSON into the editor or load a sample.
3. Click **Investigate JSON**.
4. Review the diagnostic report and suspected error location.
5. If the JSON is valid, use Format or Minify as needed.
6. Copy or download the result.

## Technical Notes

JSON Crime Scene uses JavaScript's native JSON parser for validation. Additional diagnostic explanations are generated using heuristic-based checks.

Error positioning and explanations may be approximate in some cases, depending on the browser's error reporting and the input structure. The tool is intended to assist debugging, not replace a full JSON parser or guarantee automatic correction.

## Privacy

All processing happens locally in your browser. Your JSON input is not intentionally sent to an external server.

## Version

**Current version: 1.1**

## Future Improvements

- More accurate error localization.
- Interactive JSON tree viewer.
- JSON syntax highlighting.
- Improved diagnostic explanations.
- Additional debugging and validation tools.

---

Built as a lightweight JavaScript project to explore browser-based debugging, JSON parsing, and interactive developer tools.
