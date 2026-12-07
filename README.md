# Youtube-Clone
This is a Html/CSS skin-copy clone of Youtube I made to practice basics of html and CSS
# YouTube Homepage Clone

A recreation of the YouTube homepage, built with plain HTML and CSS. No frameworks, no JavaScript, just me figuring out how real websites are put together, one `div` at a time.

I made this to practice front-end fundamentals: layout, positioning, spacing, and the small details that make a page feel polished.

<!-- Add a screenshot here once you have one:
![Screenshot of the project](screenshot.png)
-->

What's in it

- **Fixed header** with the hamburger menu, logo, search bar, voice search button, and the create / apps / notifications icons on the right
- **Notification badge** sitting on the bell, just like the real thing
- **Header tooltips** that fade in when you hover over the icons ("Search", "Create", "Notifications", and so on)
- **Mini sidebar** pinned to the left with Home, Explore, Subscriptions, Originals, YouTube Music, and Library
- **Video grid** with three columns, thumbnails, duration badges, titles, channel names, and view counts
- **Channel info cards**: hover over a channel's profile picture and a little card pops up with their name and subscriber count
- Every thumbnail and title links out to the actual video on YouTube

Project structure

```
.
├── index.html        # The page itself
├── general.css       # Base styles (body, paragraph defaults)
├── header.css        # Header, search bar, icons, header tooltips
├── sidebar.css       # The left sidebar
├── youtube.css       # Video grid, video cards, channel tooltips
└── thumbnails/       # All images and SVG icons
```

I split the CSS into separate files so each part of the page has its own home. It made things much easier to find when something looked off.

How to run it

There's nothing to install.

1. Download or clone this repo
2. Open `index.html` in your browser

That's it.

If you want, you can also use the Live Server extension in VS Code so the page refreshes every time you save.

What I learned

- Flexbox for the header and sidebar items, and **CSS Grid** for the video grid and each video's info section
- Absolute and relative positioning, like the duration badge sitting on top of a thumbnail and the notification count on the bell
- **Fixed positioning** to keep the header and sidebar in place while the page scrolls
- Hover effects and transitions for tooltips (`opacity` + `pointer-events` is a neat combo)
- Why HTML structure matters. I spent a while wondering why only one channel tooltip worked. The answer: the tooltip has to live *inside* its `.profile-picture-container` for the `:hover` selector to find it. One misplaced closing `</div>` was the whole problem.
- Aligning wrapped text in flex columns (`text-align: center` is your friend)

Known limitations

This is a learning project, so it's not perfect. Things that don't work (yet):

- It isn't responsive, so it's designed for a desktop-sized screen
- The search bar, hamburger menu, and buttons are visual only, with no JavaScript behind them
- The videos are hard-coded in the HTML
- Tooltips on the rightmost column can run close to the screen edge

Ideas for later

- Make the hamburger menu expand and collapse the sidebar
- Add responsive layouts for tablets and phones
- Make the search bar actually filter videos
- Load videos from a JavaScript array instead of copy-pasting HTML
- Add a dark mode

Credits

- Design and layout inspired by [YouTube](https://www.youtube.com)
- Fonts from [Google Fonts](https://fonts.google.com) (Roboto, Montserrat)
- All thumbnails, channel names, and videos belong to their original creators. This project is for learning only and isn't affiliated with YouTube or Google.

---

Built by Pranav Arun. If you spot a bug or have a suggestion, I'd love to hear it.
