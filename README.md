<div align="center">

# Spotify Web Player Clone

**A static HTML and CSS recreation of the Spotify web player layout, built as a front-end practice project.**

[![Live demo](https://img.shields.io/badge/Live_demo-Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://gentle-dolphin-6041ae.netlify.app/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![Font Awesome](https://img.shields.io/badge/Font_Awesome_6-528DD7?style=for-the-badge&logo=fontawesome&logoColor=white)

**[View it live](https://gentle-dolphin-6041ae.netlify.app/)**

</div>

---

## What it does

- **Two-panel layout**: a left sidebar (Home, Search, and Your Library with "Create playlist" and "Browse podcasts" cards) next to a scrolling main area.
- **Main area** with a sticky top bar and rows of playlist cards ("Recently played", "Featured Charts") that wrap onto new lines as the window narrows.
- **Bottom player bar** fixed to the screen: album art and track title, playback icons, a seek bar and a volume slider.
- **Custom sliders**: the seek and volume range inputs are restyled with a green thumb and a slim track (WebKit/Blink browsers such as Chrome, Edge and Safari; Firefox shows its own slider).
- Below 1000px wide, a media query hides the "Explore Premium" button and the forward arrow.

> It's a visual mockup with no JavaScript, so the buttons and sliders don't play anything.

## Built with

- **HTML5** and **CSS3**: flexbox, `position: sticky` and `fixed`, and `::-webkit-slider-thumb` / `::-webkit-slider-runnable-track` for the sliders
- **Font Awesome 6.4.2** icons, loaded from cdnjs
- **Google Fonts**: Montserrat and Material Symbols Outlined
- Hosted on **Netlify**

## Run it locally

There's no build step or dependency to install.

```bash
git clone https://github.com/Akshayy67/spotify-clone.git
cd spotify-clone
```

Then open `index.html` in a browser.

## How it works

- **`index.html`**: a `.main` flex container holds `.sidebar` and `.main-content`, and `.music-player` sits fixed along the bottom.
- **`style.css`**: the cards wrap with `flex-wrap`, `.sticky-nav` stays pinned while the content scrolls, and the range inputs are restyled with vendor pseudo-elements.
- **`ASSETS/`**: card artwork, album art, and the player and control icons.

---

<sub>Built for learning only. Not affiliated with or endorsed by Spotify.</sub>
