# Accessibility

I want everyone preparing for DP-800 to be able to read and get around these notes, including people who use a
keyboard instead of a mouse, a screen reader, screen magnification, high zoom or any other assistive technology. This
statement covers what the site does today, how it was last checked, where it still falls short, and how to tell me
about a barrier.

> [!NOTE]
> **Target: [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/).** This is the goal that guides the work, not a claim of
> conformance. I've checked the site against it myself, as described under [Latest Check](#-latest-check); no third
> party has audited it.

---

## ✅ What's in Place

- **Keyboard:** every link and control works from the keyboard and shows a clear focus outline. A **Skip to content**
  link comes first on every page. The navigation drawer moves focus inside when it opens, keeps it there while it's
  open, and returns it to the menu button when it closes. **Esc** closes both the drawer and search. Code samples, and
  wide tables and diagrams that scroll sideways, can take keyboard focus, so you can scroll them with the arrow keys.
- **Search:** open it with **Ctrl+K** (**Cmd+K** on a Mac) or **/**. It uses a native dialog, the number of results is
  announced as you type, and the arrow keys move through the results.
- **Screen readers:** each page declares its language and uses landmarks for the header, navigation, main content and
  footer. The page list, the breadcrumb, the **On this page** outline, the previous/next links and the floating
  **Home** and **Back to top** buttons each sit in a labelled navigation region, the page list marks the page you're
  on, and icon-only buttons have text labels. Headings follow in order without skipping levels.
- **Platform flags:** each "Applies to" pill names its platform and its status in words, so **GA**, **preview** and
  **not available** don't depend on the pill's colour or icon.
- **Images and diagrams:** every image has alt text. Each diagram sits in a figure with a caption that sums up what it
  shows, and a screen reader announces that caption as the diagram's name. If JavaScript is off, you see the diagram's
  text definition instead of an empty box.
- **Colour and contrast:** all text, including code highlighting, meets the WCAG AA contrast ratio of 4.5:1 in both the
  light and dark themes, measured with the drifting background clouds at their strongest. Links in running text are
  underlined, and callouts carry an icon and a title as well as a colour, so colour is never the only signal. The site
  follows your operating system's light or dark setting until you choose one.
- **Motion:** if your device asks for reduced motion, animations and smooth scrolling are turned off, and the
  background code rain is hidden.
- **Zoom and small screens:** the layout reflows down to 320 pixels wide (the equivalent of 400% zoom) without the page
  scrolling sideways. The page list folds to an icon rail and then to a drawer, and **On this page** folds into a card
  under the page title.
- **Print:** printing drops the navigation and prints the notes in black on white.

## 🔍 Latest Check

**December 3, 2026.** I checked all nine pages in both themes with [axe-core](https://github.com/dequelabs/axe-core)
4.14.1 against the WCAG 2.0, 2.1 and 2.2 Level A and AA rules and axe's best-practice rules, at desktop width (1,280
pixels) and at 320 pixels, loading each page fresh in each theme and waiting for every diagram to render. I also ran it
with search open and showing results, with the navigation drawer open, with the page list folded to its icon rail, and
with the **On this page** card open and the floating buttons showing.

Axe can't measure text on gradients, under the background clouds or in generated content, so I measured that
separately with a script that layers the page's real backgrounds: the home page banner at widths from 320 to 1,600
pixels, page and card labels, pills, step numbers, tooltips, search results and diagram labels. By hand, I checked
tabbing forwards and backwards from the top of each page, that hidden controls can't take focus, focus indicators
(including on the search field), reflow at 320 pixels, keyboard access to anything that scrolls sideways, heading
levels, table headers, alt text and how diagrams are named.

That first pass found these WCAG failures:

- **Contrast (1.4.3):** text on the home page banner; page labels and card badges in the light theme, especially the
  amber, cyan, orange and teal ones; links and the breadcrumb separator where a background cloud drifts underneath;
  the GA, Preview and Maintainer pills; some code highlighting colours in both themes; the numbers in numbered steps;
  and page names and highlighted words in search results
- **Use of colour (1.4.1):** links in running text stood out by colour alone
- **Keyboard (2.1.1):** wide tables and diagrams that scroll sideways on a phone couldn't take keyboard focus
- **Focus not obscured (2.4.11):** with the navigation drawer open, tabbing past its last link moved focus to a link
  hidden behind the drawer
- **Name, role and value (4.1.2):** each search result put a link inside a list option
- **Label in name (2.5.3):** the search close button showed "Esc" but was named "Close search"

Reviewing the fixes turned up one more: a **GA** pill showed its status only with a green tick, so a screen reader
announced the platform without it (**info and relationships, 1.3.1**). The best-practice rules also flagged footer
headings that skipped levels, empty table header cells, the floating buttons sitting outside any landmark and diagrams
without a name.

All of them were fixed. A re-check of the same pages, themes, widths and states found no violations, and every
measured text now reaches at least 4.5:1, or 3:1 for large text.

Automated tools catch only part of what matters, so treat this as a self-assessment, not a guarantee.

## 💻 Supported Environments

The site is built for current versions of Microsoft Edge, Google Chrome, Mozilla Firefox and Apple Safari, on desktop
and mobile. If something doesn't work with NVDA, JAWS, Narrator, VoiceOver, TalkBack or another assistive technology,
treat it as a bug and report it.

## ⚠️ Known Limitations

- **Not yet tested by a screen-reader user.** The checks above are automated or done by keyboard. Nobody has yet worked
  through the notes with NVDA, JAWS or VoiceOver.
- **No automated check runs when the site is built,** so a later change could introduce a problem that stays until the
  next manual check.
- **The automated checks ran in Chrome only.** The keyboard and layout features use standard HTML that current Edge,
  Firefox and Safari support, but they weren't re-tested in each browser.
- **Diagrams are drawn as images.** A screen reader gets each diagram's name from its caption, plus the explanation in
  the text around it, but it may not be able to follow the diagram's structure box by box.
- **Wide tables and diagrams scroll sideways** on narrow screens rather than shrinking the text. You can scroll them
  with the keyboard, but it can still be awkward with a screen magnifier.
- **English only.** The notes follow the English version of the exam and Microsoft's English documentation.

## 🐞 Reporting a Barrier

If something gets in your way, please
[open an issue](https://github.com/marcogrimaldi29/dp-800-study-notes/issues/new?template=ISSUE_TEMPLATE.md), choose
**Site bug**, and start the title with **"Accessibility:"**.

It helps to include:

- What you were trying to do, and what got in the way
- A link to the page or section
- Your device, operating system and browser
- Any assistive technology you use, with its version if you know it
- A screenshot or recording, only if you're comfortable sharing one

You never need to share anything about your own functional diversity, only what went wrong. If you can't use GitHub,
send me a private message on [LinkedIn](https://www.linkedin.com/in/marco-grimaldi29/) instead, starting it with
**"Accessibility: DP-800 Study Notes"**.

## 🔄 What Happens Next

Barriers that stop you reading or moving around the notes come first, ahead of other site bugs and content
suggestions. I maintain the site on my own, so fixes are best effort, as the
[contributing guide](https://github.com/marcogrimaldi29/dp-800-study-notes/blob/main/.github/CONTRIBUTING.md) explains.
If a fix will take a while, I'll suggest a workaround on the issue where there is one.

---

*Last reviewed: December 3, 2026.*
