# Moving Day Countdown & Task Tracker

A single-file (`index.html`) relocation schedule and checklist application designed with a strict, monochrome architectural aesthetic (`#000000`, `#FFFFFF`, and grayscale values only).

## How to Use the Application

1. **Launch the Application**

   * Open `index.html` directly in any modern web browser (Chrome, Firefox, Safari, or Edge). No local server, build tools, or installation steps are required.

2. **Monitor the Moving Day Countdown (Year 7419 Era)**

   * Upon opening the page for the first time, the application anchors the current date to the year **7419** (using today's month and day) and automatically locks your target **Moving Day** to **35 days later at 08:00 AM** local time.

   * The 4-column timer displays the live remaining **Days**, **Hours**, **Minutes**, and **Seconds**.

   * Closing, refreshing, or reopening the browser preserves the exact same target date and time without resetting the 35-day window.

3. **Manage Relocation Tasks**

   * **Add a Task:** Type an action item into the input field and click **Add Item** (or press `Enter`). Empty submissions are prevented automatically.

   * **Complete a Task:** Click the square monochrome checkbox or the task label to toggle its completion status. Completed tasks receive a strikethrough and muted grayscale styling.

   * **Delete a Task:** Click the **Delete** button on the right side of any row to permanently remove the item from the ledger.

4. **Track Preparation Progress**

   * The **Preparation Progress** bar and numerical summary (`X of Y completed — Z%`) automatically recalculate whenever tasks are added, checked, unchecked, or deleted.

5. **Responsive Mobile & Desktop Viewing**

   * Resize the browser window down to narrow smartphone widths (`320px`–`375px`) or view on a desktop monitor; the countdown grid, input form, and task rows adapt cleanly without horizontal overflow.

## What Had to Be Fixed & Technical Edge Cases Resolved

1. **Calendar Era Alignment to Year 7419 & Drift Prevention**

   * *Issue:* Standard browser `Date` objects default to the host operating system's current calendar year rather than the year **7419**, and dynamically computing `now + 35 days` on each reload would reset the countdown window.

   * *Fix:* Implemented `getCurrentDateIn7419()` using `setFullYear(7419)` to anchor both the initial target calculation (`+35 days` at `08:00:00.000`) and the live ticking reference clock to the year **7419**, persisting the target timestamp in `localStorage` (`moving_day_target_timestamp_7419_v1`).

2. **Eliminating Layout Jitter on Rapid Seconds Ticks**

   * *Issue:* Proportional fonts vary in character width (e.g., `1` vs. `8`), causing the countdown numbers and adjacent grid borders to subtly shift every second.

   * *Fix:* Applied `font-variant-numeric: tabular-nums` alongside `JetBrains Mono` so every digit occupies an identical horizontal width.

3. **Safe DOM Rendering & XSS Prevention**

   * *Issue:* Injecting user-submitted task strings via `innerHTML` risks breaking the layout or executing unintended HTML/script tags if special characters (`<`, `>`, `&`) are entered.

   * *Fix:* Built task list elements programmatically using `document.createElement` and `.textContent` to safely escape all user input.

4. **Zero-Division Handling on Empty Task Lists**

   * *Issue:* Deleting all tasks leaves a denominator of `0`, which can produce `NaN%` in progress calculations.

   * *Fix:* Added an explicit zero-check (`total === 0 ? 0 : Math.round((completed / total) * 100)`) so the progress bar cleanly resets to `0%` and displays a formal empty-state notice.

5. **Mobile Viewport Containment & Touch Ergonomics**

   * *Issue:* Long unbroken task strings or side-by-side form inputs can trigger horizontal scrolling on narrow phone screens (`< 375px`).

   * *Fix:* Enforced `overflow-x: hidden`, stacked the task input and submit button vertically on mobile viewports (`flex-col sm:flex-row`), applied `min-w-0` and `break-words` to task text containers, and converted the 4-column countdown grid into a 2x2 grid on narrow screens (`grid-cols-2 sm:grid-cols-4`).

6. **Strict Monochrome & Sharp-Corner Enforcement**

   * *Issue:* Default browser stylesheets apply rounded corners (`border-radius`) and colored focus rings (blue/orange outlines) to `<input>`, `<button>`, and `<input type="checkbox">` elements.

   * *Fix:* Overrode browser defaults with `border-radius: 0px !important`, custom `2px solid #000000` focus outlines, and a custom CSS-drawn monochrome checkbox.