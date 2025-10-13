> [!Important]
> TamperMonkey >= 5.0 requires special settings to run Speedrun in Chrome.  These changes are required to enable Speedrun to run javascript on GitHub.

1. On the TamperMonkey menu, click Dashboard <br><img width="286" alt="image" src="https://github.com/No-Backspace-Crew/Speedrun/assets/97474956/837ffdac-2d0b-4f36-94f6-472bb704c69a">
2. Click the `Settings` tab
3. Set `Config mode` to `Advanced` <br><img width="849" alt="image" src="https://github.com/No-Backspace-Crew/Speedrun/assets/97474956/f6168bd2-f2f3-4c2c-837d-1132eaf1ed91">
4. Under `Security`, change `Modify existing content security policy (CSP) headers` to `Remove entirely (possibly insecure)`.  If you do not want to do this, use [FireFox](https://firefox.org), this setting is not required.
5. Click the `Save` button <br><img width="734" alt="image" src="https://github.com/No-Backspace-Crew/Speedrun/assets/97474956/c595c9c9-70b1-4a14-989c-86ed41a0a63b">
6. Enable Chrome Developer mode. It is required for the latest versions of TamperMonkey >=5.2 because Chrome [is transitioning to Manifest V3](https://developer.chrome.com/blog/resuming-the-transition-to-mv3)
   1. Open `chrome://extensions/` in the location bar
   2. On the top right, turn on `Developer mode`.
7. Enable `Allow User Scripts`
   1. Right click on the Tampermonkey extension in the toolbar and click `Manage Extension` or navigate to the extension by opening `chrome://extensions/` in the location bar.<br><img width="253" height="362" alt="image" src="https://github.com/user-attachments/assets/d2a6cb17-4e69-44ad-ace8-8e22b1570c41" />
   2. Locate the setting `Allow User Scripts` and enable it.<br><img width="676" height="82" alt="image" src="https://github.com/user-attachments/assets/5cd8cef1-79b4-4960-9363-2c62c84169b3" />
