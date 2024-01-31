> [!Important]
> TamperMonkey >= 5.0 requires special settings to run Speedrun.  These changes are required to enable Speedrun to run javascript on GitHub.

1. On the TamperMonkey menu, click Dashboard <br><img width="286" alt="image" src="https://github.com/No-Backspace-Crew/Speedrun/assets/97474956/837ffdac-2d0b-4f36-94f6-472bb704c69a">
2. Click the `Settings` tab
3. Set `Config mode` to `Advanced` <img width="849" alt="image" src="https://github.com/No-Backspace-Crew/Speedrun/assets/97474956/f6168bd2-f2f3-4c2c-837d-1132eaf1ed91">
4. Under `Security`, change `Modify existing content security policy (CSP) headers` to Yes
5. Click the `Save` button <img width="858" alt="image" src="https://github.com/No-Backspace-Crew/Speedrun/assets/97474956/0c8e7fc4-b770-4401-9b43-b65492962d2f">
6. While you're at it enable Chrome Developer mode. Future versions of TamperMonkey are going to require it when Chrome starts [mandating Manifest V3](https://developer.chrome.com/blog/resuming-the-transition-to-mv3)
   1. Go to [chrome://extensions/](chrome://extensions/)
   2. At the top right, turn on Developer mode.