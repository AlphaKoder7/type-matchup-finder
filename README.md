# Type Matchup Finder

A Pokémon type-matchup lookup tool. Search for a Pokémon by name and see what types it's weak to and strong against.

## Usage

No install needed. Just open `type-matchup-finder.html` in any web browser (double-click the file, or drag it into a browser window).

## Build as a desktop app (Windows)

You can wrap this into a standalone `.exe` so it runs like a normal desktop app, using a free tool called Nativefier.

1. **Install Node.js**, if you don't already have it: https://nodejs.org (this also installs `npm`).

2. **Install Nativefier** by opening a terminal (Command Prompt or PowerShell) and running:

   ```
   npm install -g nativefier
   ```

3. **Build the app.** From the terminal, run the following command, replacing the path with the actual full path to `type-matchup-finder.html` on your machine:

   ```
   nativefier "file:///C:/path/to/type-matchup-finder.html" --name "Type Matchup Finder" --single-instance
   ```

   Use forward slashes in the path, even on Windows.

4. **Find the app.** Nativefier creates a folder named `Type Matchup Finder-win32-x64` in whatever directory you ran the command from. Inside it is `Type Matchup Finder.exe` — that's the app. You can move this whole folder anywhere you like (it needs to stay together as a folder, not just the `.exe` by itself).

5. **First launch.** Windows SmartScreen may show an "unknown publisher" warning the first time you open the app — that's expected for an app that isn't code-signed. Click "More info" then "Run anyway" to continue.
