# மொழியே மருந்து — Tamil Vowels & Breath

An interactive educational visualization showing how breath flows through the body while pronouncing Tamil vowels. This app combines anatomical awareness with language learning.

## Features

- **12 Tamil Vowels** (அ ஆ இ ஈ உ ஊ எ ஏ ஐ ஒ ஓ ஔ)
- **Animated Breath Flow** - Glossy soap bubble animations flowing from each vowel's origin point to the mouth
- **Anatomical Visualization** - Full body diagram showing the energy channel
- **Bilingual Descriptions** - Tamil and English explanations for each vowel
- **Interactive Controls** - Click any vowel to see its breath path and description
- **Fine-tuning Support** - Console logging of vowel positions for easy coordinate adjustments

## How to Use

1. Open `index.html` in a web browser
2. Click any Tamil vowel button at the bottom to start the animation
3. Watch as blue soap bubbles flow from the vowel's origin point to the mouth
4. Read the bilingual description on the right panel
5. Open browser Developer Tools (F12) → Console to see vowel coordinates for fine-tuning

## File Structure

```
tamil-vowels-breath/
├── index.html          # Main application
├── assets/
│   └── body.jpeg       # Anatomical body reference image
└── README.md
```

## Technical Stack

- Vanilla HTML5, CSS3, and JavaScript
- SVG-based graphics with gradients and animations
- requestAnimationFrame for smooth bubble animations
- Web Speech API for optional voice recognition

## Vowel Starting Points

Each vowel can be fine-tuned by editing the `VOWELS` array in `index.html`:

```javascript
{ id:"a", glyph:"அ", rom:"a", x:512, y:150, color:"#6ba3d4", ... }
```

Check the browser console when clicking each vowel to see its current coordinates.

## Development

To modify vowel positions:
1. Open the file in a code editor
2. Click vowels in the app and note their coordinates from the console
3. Edit the `x` and `y` values in the VOWELS array
4. Save and refresh the browser to see changes

## License

Educational project for Tamil language learning.
