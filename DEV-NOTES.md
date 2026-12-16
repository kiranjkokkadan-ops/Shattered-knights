# Shattered Knights: developer notes

A 2D platform fighter that runs in the browser. The whole game is one file: `index.html` (about 1.8 MB, sprites included). No build step, no dependencies, no server.

Current version: **0.2.1** (shown at the bottom of the title screen).

## Host it for free (pick one)

All three are free for a game this size and give you a public link anyone can open.

### Option A: Cloudflare Pages (recommended)
Free with no bandwidth cap, and it can later run the online-play server on the same account.
1. Make a free account at dash.cloudflare.com, then go to Workers & Pages, Create, Pages, Upload assets.
2. Name the project (for example `shattered-knights`) and drag in the `shattered-knights-game` folder.
3. Click Deploy. Your link will be `https://shattered-knights.pages.dev`.

### Option B: GitHub Pages
1. Make a free GitHub account and create a new public repository (for example `shattered-knights`).
2. Upload `index.html` to it (Add file, Upload files).
3. Go to Settings, Pages, set Source to "Deploy from a branch", branch `main`, folder `/ (root)`, then Save.
4. After a minute your link will be `https://YOUR-NAME.github.io/shattered-knights/`.

### Option C: Netlify Drop
Go to app.netlify.com/drop and drag the folder in. You get a link immediately. Create a free account to keep it.

A custom domain (like shatteredknights.com) is optional and is the only thing that costs money (about 10 dollars a year). The free links work fine.

## Updating the game

1. Get the new `index.html` (ask me for the change, I send back the full file with the version number raised).
2. Replace the old file:
   - **Cloudflare Pages:** open the project, Create deployment, upload the folder again. Or connect it to a GitHub repo and it redeploys by itself on every change.
   - **GitHub Pages:** open `index.html` in the repo, click the pencil or upload the new file over it, and Commit. The site refreshes in about a minute.
   - **Netlify:** drag the folder onto the project's Deploys page.
3. Open your link and hard-refresh (Ctrl+Shift+R, or Cmd+Shift+R on Mac). Check the version number on the title screen.

Tips:
- Keep the version in `const VERSION='x.y.z'` near the top of the script. Raise it with every change so you can tell which build is live.
- Using GitHub gives you free history. Every update is saved and you can roll back to any earlier version in two clicks.
- Test a new build first by opening the local file in your browser before you upload it.
- Keep a backup copy of the previous `index.html` if you're not using GitHub.

## Status of online play

Step 1 is done in this version:
- The game logic runs on a fixed 60 steps per second, independent of the monitor's refresh rate.
- Inputs are packed into a small number per player per step.
- The game state can be saved and restored exactly (`snap()` and `restore()`).
- The CPU's random choices use a seeded generator.
- A headless test (`tests-determinism.js.txt`, rename to `.js` and run with Node) confirms that two runs with the same inputs end in identical states, and that restoring a saved state gives identical results.

Still to build: the connection between two players (WebRTC plus a small signaling server), the lobby and room codes, and rollback netcode.

## Art note
The character art was generated with Google Gemini and OpenAI ChatGPT. Releasing the game for free is fine. Before you sell it or run ads, read the current terms of both tools, and keep a note of which tool made which images. Also be aware that purely AI-generated images may get little or no copyright protection in some countries, which means others could be allowed to reuse the sprites.

## Using GitHub and Cloudflare together (recommended)
1. Put `index.html` and `README.md` in a GitHub repository (it can be private).
2. In Cloudflare, go to Workers & Pages, Create, Pages, Connect to Git, and pick the repository. Leave the build command empty and set the output directory to `/`.
3. From then on, every change you commit to GitHub is deployed to your Cloudflare link automatically, and GitHub keeps the full history so you can roll back.
