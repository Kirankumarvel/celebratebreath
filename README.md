# 🧘 Celebrate Breath – Meditation Visualizer

A calm, interactive meditation website that guides you through breathing techniques with rich, real-time animations.  
Inhale, hold, exhale — and let the visuals flow with you.

![Screenshot of the meditation interface](screenshot.png)

> Replace `screenshot.png` with your own screenshot file (or update the image path).

---

## ✨ Features

- **Four meditation modes**
  - **Pranayama** – smooth circular expansion with a soft glow
  - **Box Breathing** – static square with a pointer tracing each edge in sequence
  - **Mindfulness** – lotus bloom opens on inhale and closes on exhale
  - **Vipassana** – flickering flame grows and recedes with the breath

- **Live instruction overlay**  
  Displays the current phase (**inhale**, **hold**, **exhale**) with guidance text.

- **Adjustable breath cycles**  
  Each mode has configurable inhale / hold / exhale durations.

- **Immersive animated visuals**  
  Glows, gradients, particles, and smooth easing for a calming experience.

- **Responsive & self-contained**  
  Works on desktop and mobile from a single HTML file with no external dependencies.

- **Automatic pause/resume**  
  Animation pauses when the tab is hidden to reduce resource usage.

---

## 🚀 Getting Started

1. Open the HTML file in any modern browser.
2. Click a mode card below the canvas to switch techniques.
3. Follow the on-screen instruction and breathe with the rhythm.
4. Stay present and let the animation guide each cycle.

---

## 🛠️ Customization

Breathing timing, colors, and mode behavior can be adjusted in the `CONFIGS` object in JavaScript:

```javascript
const CONFIGS = {
  pranayama: {
    inhaleDuration: 4,
    holdInDuration: 0,
    exhaleDuration: 4,
    holdOutDuration: 0,
    colors: {
      primary: '#e8b07a',
      secondary: '#c8844a'
    }
  }
  // ...other modes
};
```

- **Adjust timing**: `inhaleDuration`, `holdInDuration`, `exhaleDuration`, `holdOutDuration`
- **Change colors**: edit `primary` / `secondary` hex values
- **Add a new mode**: duplicate a config and implement its draw behavior

---

## 🧩 Tech Stack

- **HTML5** – structure
- **CSS3** – styling, glass-morphism UI, responsive layout
- **Canvas API** – procedural rendering and animation
- **Vanilla JavaScript** – lightweight logic with no frameworks

---

## 🙏 Inspiration

Built with a focus on mindfulness and self-care.

Inspired by:
- Traditional **Pranayama**
- **Vipassana** meditation
- Modern **Box Breathing** practices

---

## 📄 License

Feel free to use, modify, and share this project for personal or educational purposes.

If you build something with it, a mention or credit is always appreciated 💛

---

**Breathe deeply. Stay present. Celebrate each breath.** 🌬️
