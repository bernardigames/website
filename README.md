# Bernardi Games Website

A simple static web page listing browser games made by Bernardi Games, so you and your family can find and launch them without remembering each URL.

## Current Games

- **Stick Fighter** — https://stickfighter.bernardi.games ([GitHub](https://github.com/bernardigames/stick-fighter))
- **Cave Explorer** — https://cave.bernardi.games ([GitHub](https://github.com/bernardigames/cave-explorer))
- **Yolk Shift** — https://yolk-shift.bernardi.games ([GitHub](https://github.com/bernardigames/yolk-shift))
- **Lazer Chaser** — https://lazer-chaser.bernardi.games ([GitHub](https://github.com/bernardigames/lazer-chaser))

## Project Structure

- `index.html` — Page header and the list of game cards
- `styles.css` — Layout and styling (no JavaScript or build step required)
- `favicon.svg` — Site icon
- `images/` — Game screenshots used in the cards

## How to Add a New Game

1. **Add screenshots to `images/`**
   Save a 16:10 screenshot of the game in `images/` (for example, `images/my-game-640.jpg` at `640x400`, and optionally a smaller mobile version `images/my-game-420.jpg` at `420x263`).

2. **Add a card to `index.html`**
   Inside `<ul class="game-list">` in `index.html`, copy and paste a new `<li>` block in the order you want it to appear:

   ```html
   <li>
     <article class="game-card">
       <a class="game-shot" href="https://mygame.bernardi.games" target="_blank" rel="noopener noreferrer">
         <img
           src="images/my-game-640.jpg"
           srcset="images/my-game-420.jpg 420w, images/my-game-640.jpg 640w"
           sizes="(max-width: 720px) 100vw, 50vw"
           alt="Short description of what the screenshot shows"
           width="640"
           height="400"
           loading="lazy"
         >
       </a>
       <div class="game-info">
         <h2><a href="https://mygame.bernardi.games" target="_blank" rel="noopener noreferrer">My Game</a></h2>
         <p class="game-desc">Short one- or two-sentence description of the game.</p>
         <div class="game-links">
           <a class="game-url" href="https://mygame.bernardi.games" target="_blank" rel="noopener noreferrer">https://mygame.bernardi.games</a>
           <!-- Include the GitHub link below only if the game has a public repository -->
           <a class="game-repo" href="https://github.com/bernardigames/my-game" target="_blank" rel="noopener noreferrer">GitHub</a>
         </div>
       </div>
     </article>
   </li>
   ```

   *(If you only have one image file, you can omit the `srcset` and `sizes` attributes and just set `src`, `width`, and `height`. If the game's repository is private or does not have one, omit the `<a class="game-repo">` line.)*

3. **Preview locally (optional)**
   Open `index.html` directly in your browser, or run a quick local server:

   ```bash
   python3 -m http.server 8000
   ```

4. **Commit and push**

   ```bash
   git add images/ index.html
   git commit -m "Add My Game to game list"
   git push
   ```
