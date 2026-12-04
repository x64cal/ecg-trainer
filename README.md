# 📈 ECG Rhythm Trainer

A free, open-source tool for learning to read ECG rhythm strips. 🫀 It draws a fresh strip, you call the rhythm, and it shows you the rate, P waves, PR, and QRS tells behind the right answer. Built for EMT and nursing students.

### ▶️ **[Open the live app](https://x64cal.github.io/ecg-trainer/)**

---

## ✨ What it does

- 🎯 **Quiz mode** — a generated rhythm strip and four choices. Guess, then get the breakdown of why it's that rhythm, with a running score and streak.
- 📚 **Reference mode** — every rhythm in one place with its strip and what to look for, for straight studying.
- 🩺 Covers the core rhythms: normal sinus, sinus brady, sinus tach, SVT, a-fib, a-flutter, V-tach, V-fib, and asystole.

## 🧠 How it works

Each strip is generated from scratch, not a stored image. The waveform is built by placing P-QRS-T complexes on a timeline with per-rhythm rate, regularity, and morphology (narrow vs wide, sawtooth flutter, fibrillating baseline, chaotic V-fib, flat asystole), then drawn as an SVG over real ECG-paper grid. So every question looks a little different, like a real monitor.

## 🚀 Run it yourself

One `index.html` file, no build step, no dependencies. 📴 Works offline.

1. ✅ Use the hosted one: [x64cal.github.io/ecg-trainer](https://x64cal.github.io/ecg-trainer/)
2. 💻 Download `index.html` and open it in any browser.
3. 🍴 Fork it and host your own copy on GitHub Pages.

## ⚠️ Important

This is a **study tool, not a medical device**. The strips are simplified for learning. Real rhythm interpretation happens on a real monitor with a real patient, in more than one lead. Nothing here is for clinical use or medical advice.

## 🛠️ Tech

Plain HTML, CSS, and JavaScript in one file. Strips and charts are hand-drawn SVG. No framework, no tracking, no analytics.

## 📄 License

MIT. See [LICENSE](LICENSE). Built by Calvin Spear. ⚕️💻
