<div align="center">

# INTERACTIVE LAUNCH ORDER BUTTON

### A playful order button that folds, loads, and launches a T-shirt.

An interactive front-end animation demo that turns a simple **Order** click into a miniature launch sequence. Built with HTML, CSS, JavaScript, inline SVG artwork, and GSAP, it folds a T-shirt into a cannon and reveals an **Ordered** confirmation.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![GSAP](https://img.shields.io/badge/GSAP-3.2.6-88CE02?style=for-the-badge&logo=greensock&logoColor=white)](https://gsap.com/)
[![Splitting.js](https://img.shields.io/badge/Splitting.js-text_animation-6C63FF?style=for-the-badge)](https://splitting.js.org/)

</div>

## About the Project

**Interactive Launch Order Button** is a small, self-contained browser experience focused on a playful, animated button. When clicked, the button's label changes from **Order** to **Ordered** as an SVG T-shirt folds, drops into a tiny cannon, and launches out of the button.

This is a **front-end demonstration**, not a real ordering system. It does not submit orders, connect to a store, or include a backend or checkout flow.

## Project Preview

<div align="center">

### Experience the Launch

![Interactive Launch Order Button](assets/Order.webp)

</div>

## Key Features

- **Interactive order button:** Starts the sequence on click; clicking again after it completes resets it for another run.
- **Sequenced GSAP animation:** Scales the button, moves the shirt, folds its SVG arms and hem, loads it into the cannon, and launches it.
- **Animated text:** Uses per-character motion to transition from **Order** to **Ordered**.
- **Inline SVG graphics:** The shirt and cannon artwork are embedded directly in `index.html`.
- **Color variation:** Sets a random shirt hue on page load and chooses a new hue when resetting the completed animation.
- **Launch sound:** Attempts to play a cannon sound effect when the shirt launches. Browser audio policies and network access may affect playback.
- **Pressed-button feedback:** CSS reduces the button shadow while it is active.

## Technologies Used

| Technology | Role |
| --- | --- |
| HTML5 | Defines the button, text, page structure, and inline SVG illustrations. |
| CSS3 | Styles and clips the button and shirt artwork, and provides pressed-state feedback. |
| JavaScript (Vanilla) | Handles click behavior, timeline setup, random hues, and audio playback. |
| SVG | Provides the T-shirt and cannon graphics animated by the script. |
| [GSAP 3.2.6](https://cdnjs.cloudflare.com/ajax/libs/gsap/3.2.6/gsap.min.js) | Runs the button, folding, loading, launch, and text animations. |
| [Splitting.js](https://unpkg.com/splitting/dist/splitting.min.js) | Splits button text into characters for staggered animation. |
| [Normalize.css 5.0.0](https://public.codepenassets.com/css/normalize-5.0.0.min.css) | Normalizes browser-default styles. |
| Browser DOM and HTML audio | Finds and updates page elements and plays the launch sound. |

GSAP, Splitting.js, and Normalize.css are loaded from external CDNs in `index.html`; an internet connection is required to fetch them and the sound file.

## Project Structure

```text
Order Button/
├── .vscode/
│   └── settings.json
├── assets/
│   └── Order.webp
├── index.html
├── script.js
├── style.css
├── LICENSE
└── README.md
```

## Getting Started

### 1. Clone the repository

Replace the placeholders with your GitHub username and repository name:

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
```

### 2. Open it in Visual Studio Code

```bash
code .
```

### 3. Run locally

No package installation or build step is required. For the most reliable experience, serve the folder over local HTTP:

1. Open the project folder in VS Code.
2. Install the **Live Server** extension if it is not already installed.
3. Open `index.html`, then select **Go Live** (or right-click the file and choose **Open with Live Server**).

The workspace Live Server setting uses port `5501`. You can also open `index.html` directly in a modern browser. Keep an internet connection available for the CDN libraries and remote sound file.

## How It Works

1. **Prepare the page:** `Splitting()` divides the button labels into characters. JavaScript selects the SVG shirt segments and initializes the artwork and a random shirt hue.
2. **Wait for the click:** The main GSAP timeline is created paused. Clicking the button at the start plays it.
3. **Transition the button:** The button scales up, the **Order** characters move away, and the shirt shifts into position.
4. **Fold the shirt:** The left and right SVG arms rotate inward. The hem and clip regions animate to complete the fold while the cannon moves into place.
5. **Load the cannon:** The shirt rotates and moves down toward the cannon, which bounces and then lowers.
6. **Launch and confirm:** The cannon animation reveals and launches the shirt, plays the sound effect, and reveals **Ordered** character by character.
7. **Reset for another run:** Once the timeline is complete, the next click selects a new shirt hue and resets the timeline to its paused starting state. Click again to play the animation again.

## Future Improvements

- Add reduced-motion support and keyboard/focus styling for a more accessible interaction.
- Provide a graceful visual fallback if the remote sound cannot load or play.
- Make the animation easier to configure, including its timing and color palette.
- Add an optional integration with a real order flow if the demo is extended into a commerce experience.

<div align="center">

## Author

**RAHUL DE**

[![MIT License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

This project is distributed under the [MIT License](LICENSE).

**Created with ❤️ by RAHUL DE**

</div>
