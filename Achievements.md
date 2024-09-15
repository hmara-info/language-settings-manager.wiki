## Achievements

"Achievements" is a feature of the extension that allows users to track and share their progress in using the Ukrainian language online. It is implemented using a combination of local storage, background scripts, and content scripts.

### How it Works

1. **Achievement Definitions:** The `ACHIEVEMENTS` object in [src/js/achievements.js](../blob/main/src/js/achievements.js) defines all available achievements. Each achievement has a unique key, type, title, and description. The type can be either "singular" (achieved once) or "stack" (achieved multiple times with milestones).

2. **Tracking Progress:** The `trackAchievement()` function in [src/js/achievements.js](../blob/main/src/js/achievements.js) is responsible for tracking progress towards achievements. It uses local storage to store the current value for each achievement. When an event occurs that should trigger an achievement, the corresponding value in local storage is incremented.

3. **Milestone Checks:** For "stack" type achievements, `trackAchievement()` checks if the new value matches any of the defined milestones. If it does, the achievement is considered unlocked.

4. **Achievement Notification:** When an achievement is unlocked, the `_displayNewAchievement()` function is called to display a notification to the user. The notification includes the title and description of the achievement, localized using the user's language preferences.

5. **Content Script Integration:** Content scripts for specific websites (e.g., Google Search, Wikipedia) use the `trackAchievement()` function to report events that should trigger achievements. Base class [js/content/default.js](../blob/main/src/js/content/default.js) implements the default achievement tracking, and subclasses can override or extend it. For example, the Google Search content script additionally tracks the number of searches performed with the language filter applied through `lr` parameter.

6. **Background Script Handling:** The background script listens for messages from content scripts and calls the `trackAchievement()` function accordingly. It also handles the display of achievement notifications.

### Example

The "gs_rewrite" achievement is a "stack" type achievement that tracks the number of Google searches performed with the language filter applied. It has milestones for 1, 100, and 1000 searches.

When the user performs a search with the filter, the Google Search content script sends a message to the background script with the "gs_rewrite" key. The background script increments the value for "AC_gs_rewrite" in local storage.

If the new value matches a milestone (e.g., 100), the achievement is unlocked and a notification is displayed to the user.

### Configuration

The "Achievements" feature can be enabled or disabled using the `FEATURES.ACHIEVEMENTS` flag in the extension's configuration. The display of achievement notifications can be controlled using the `FEATURES.ACHIEVEMENTS_DISPLAY` flag.