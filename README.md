# 🐦 FLAPPY — Endless Edition

A modern, retro-styled Flappy Bird game built with vanilla JavaScript, HTML5 Canvas, and CSS3. Navigate your bird through endless pipes with beautiful neon visuals and smooth gameplay mechanics.

## ✨ Features

- **Endless Gameplay** - Pipes spawn infinitely with increasing difficulty
- **Progressive Difficulty** - Game speed increases every 5 points
- **Neon Aesthetics** - Vibrant retro-futuristic visual style with glowing effects
- **Smooth Animations** - Fluid wing flapping, bird rotation, and twinkling stars
- **Score Tracking** - Keep track of your current score and personal best
- **Multiple Input Methods** - Play using:
  - Spacebar or Arrow Up (keyboard)
  - Mouse click or touch (pointer)
- **Responsive Design** - Consistent gameplay experience

## 🎮 How to Play

1. **Start the Game** - Click/tap on the game window or press Space/Arrow Up
2. **Flap** - Tap the screen, click, or press Space/Arrow Up to make the bird flap
3. **Navigate** - Avoid the pipes and the ground
4. **Score Points** - Pass through pipes to increase your score
5. **Game Over** - Colliding with pipes or the ground ends the game
6. **Retry** - Tap/click to restart after game over

## 🚀 Getting Started

### Option 1: Play Online
Simply open `flappy_bird.html` in any modern web browser.

### Option 2: Clone & Run Locally
```bash
git clone https://github.com/hashes030692-beep/Flappy-Bird-Endless.git
cd Flappy-Bird-Endless
# Open flappy_bird.html in your browser
```

## 🎨 Game Design

### Visual Style
- **Color Scheme**: Dark blue/black sky with neon green pipes and gold bird
- **Font**: Press Start 2P for authentic retro gaming feel
- **Effects**: Glow effects, shadow rendering, and twinkling star background

### Game Mechanics
- **Gravity**: Realistic falling physics with continuous acceleration
- **Flap Power**: Bird velocity reset with each flap input
- **Pipe Generation**: Random gap positions for varied challenges
- **Speed Scaling**: Base pipe speed increases progressively with score
- **Collision Detection**: Pixel-perfect collision with pipes and boundaries

## 📋 Technical Details

- **Canvas Size**: 420×620 pixels
- **Pipe Width**: 52 pixels
- **Gap Size**: 160 pixels
- **Bird Radius**: 15 pixels
- **Base Pipe Speed**: 2.4 pixels/frame
- **Max Pipe Speed**: 5.5 pixels/frame

## 🛠️ Built With

- **HTML5** - Game structure and semantic markup
- **CSS3** - Styling, animations (keyframes), and gradients
- **Vanilla JavaScript** - Game logic, physics, and rendering
- **Canvas API** - 2D graphics and animations

## 📱 Browser Support

Works on all modern browsers that support:
- HTML5 Canvas
- ES6 JavaScript
- CSS3 Flexbox and Keyframe Animations

## 🎯 Controls Reference

| Input | Action |
|-------|--------|
| **Spacebar** | Flap |
| **Arrow Up** | Flap |
| **Mouse Click** | Flap |
| **Touch/Tap** | Flap |

## 📈 Difficulty Scaling

| Score | Pipe Speed |
|-------|-----------|
| 0-4 | 2.4 px/frame |
| 5-9 | ~2.76 px/frame |
| 10+ | Increases by 0.36 px/frame every 5 points |
| Max | 5.5 px/frame |

## 📝 License

This project is open source. Feel free to fork, modify, and improve!

## 🤝 Contributing

Found a bug or have a cool idea? Feel free to open an issue or submit a pull request!

---

**Enjoy the game! 🎮✨**
