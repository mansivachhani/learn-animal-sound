# Learn Animal Sound

## Demo

- [learn-animal-sound.vercel.app](https://learn-animal-sound.vercel.app)

An interactive, kid-friendly web game where children tap animals to hear real animal sounds and play a simple listening challenge.

## Features

- Real animal audio clips (local assets)
- Real animal photos on cards (with emoji fallback)
- Category practice packs: All, Farm, Home, Birds, and Wild
- Category-filtered animal cards
- Tap-to-hear animal sounds
- Listening challenge mode (guess the animal from sound)
- Challenge hints that reveal the animal name's first letter and gently highlight its card
- Hint button that reveals the first letter and highlights the matching card
- Progress panel with saved stars, current streak, best streak, and pack completion meter
- Category-aware challenge and Animal Parade modes
- Animal Parade mode (auto-play through all animals)
- Clear, compact controls optimized for small screens
- Guessed Animals tracker:
  - Shows only guessed animals
  - Compact, left-aligned layout to save space
  - Green check mark for each correctly guessed animal
  - Saved in local storage
- Reward system for kids:
  - Green check animation
  - Balloon + confetti reward
  - Success tone + clap sound
  - Surprise bonus popup every 3 correct answers
- Spoken praise on correct guesses:
  - Swedish: "Bra jobbat!"
  - English: "Good job!"
- Bilingual UI with flag switch:
  - English (default)
  - Swedish
- Theme support:
  - Light mode (default)
  - Dark mode toggle with saved preference
- Jungle/forest visual background
- Continuous jungle ambience in the background, with a saved mute control
- Visible progress panel for stars, current streak, best streak, and pack completion
- Mobile-friendly touch interface

## Tech Stack

- Plain HTML, CSS, and JavaScript
- No build tools or framework required

## Project Structure

- `index.html` - complete app (UI + logic)
- `assets/audio/` - animal audio files
- `assets/images/` - visual assets
- `AUDIO_CREDITS.md` - audio source and license references

## Run Locally

From the project directory:

```bash
cd /Users/denishvachhani/Projects/LetsBuild/learn-animal-sound
python3 -m http.server 8000
```

Open in browser:

- [http://localhost:8000](http://localhost:8000)

Note: using a local HTTP server is recommended for reliable audio playback.

## How To Play

1. Tap any animal card in free play to hear its sound.
2. Tap `Next Sound` to start a challenge round.
3. Listen and tap the matching animal.
4. Tap `Hear Again` to replay the challenge sound.
5. Tap `Hint` for the first letter and a gentle visual nudge when needed.
6. Pick a category pack to focus on farm, home, bird, or wild animals.
7. Tap `Animal Parade` to auto-play sounds from the active category.
8. Track correct guesses, streaks, stars, and pack completion in the progress panel.

The first tap or key press enables audio in browsers that block autoplay.

## Language Toggle

Use the top-right flag buttons:

- `🇬🇧 EN` (default)
- `🇸🇪 SV`

All labels, prompts, and animal text switch instantly.

## Accessibility Notes

- Large tap targets for young children
- High-contrast, simple visual hierarchy
- Predictable reward feedback on correct answers

## Credits

Audio clip credits and licenses are listed in:

- `AUDIO_CREDITS.md`

## License

Project code license: add your preferred license (e.g. MIT) in a `LICENSE` file.
Audio licensing varies by source; see `AUDIO_CREDITS.md`.
