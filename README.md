🛡️ Avengers | Doomsday Archive

Five characters. Twenty chapters. An interactive Marvel fan archive built with HTML, CSS and vanilla JavaScript.






🌐 Live Demo

Open the Doomsday Archive ↗

Doctor Doom · Thor · Cyclops · Loki · Magneto

🖤 About the Project

I wanted each character to feel like the subject of a different movie poster, while the whole page still read like a single archive.

Each entry pairs a poster with four expandable chapters. On desktop, the poster switches sides as you scroll. The background gradually shifts from Doom’s muted green through Thor’s blue to the deep red of Magneto’s section.

My favorite detail is at the bottom of the page. I put my avatar in the middle of a battlefield and turned three Sentinels into social links. Hover over one of them to see where the light falls.



The footer artwork is static here. On the live site, three interactive SVG icons complete the scene.

📚 Inside the Archive

Character

Archive

Chapter to try

Poster accent

🟢 Doctor Doom

The Doomsday Archive

The Rise of Doctor Doom

#B7CE82

⚡ Thor

The Asgardian Archive

The Legacy of Asgard

#83CAFF

🕶️ Cyclops

The Mutant Archive

The Dream of Xavier

#F5CA45

⏳ Loki

The Temporal Archive

Glorious Purpose

#D8BD72

🧲 Magneto

The Magnetic Archive

Two Visions of the Future

#E47391

✨ Features

🧭 Sticky navigation keeps all five characters within reach. Each link has its own hover color and underline.

📖 Independent accordions let you keep several chapters open while you read. Try opening Loki’s first three chapters together.

🎞️ Poster zoom moves the artwork inside its frame while the title and captions stay in place.

🎨 Connected backgrounds carry the final color of each section into the next one.

🤖 Interactive Sentinel footer lights up GitHub, Instagram and LinkedIn in purple, a multicolor gradient and blue.

📱 Responsive layouts stack the poster and archive on narrow screens.

♿ Reduced motion styles disable smooth scrolling and transitions for visitors who prefer less motion.

🛠️ Built With

Technology

What I used it for

🌐 HTML5

Character articles, chapter headings, navigation and social links

🎨 Native CSS nesting

Keeping each component’s states and child selectors together

📐 CSS Grid & Flexbox

Alternating poster layouts, alignment and navigation

🌈 CSS custom properties

Character palettes, poster artwork and icon coordinates

⚡ Vanilla JavaScript

Measuring paragraphs and toggling chapters on click

✒️ Inline SVG

Scalable logos and the Instagram gradient

🚀 GitHub Pages

Hosting the static website

⚡ How the Accordions Work

The paragraphs vary in length. I wanted a short introduction and a longer character story to open smoothly without assigning the same fixed height to both.

When the page loads, JavaScript reads each paragraph’s clientHeight.

It saves that value in data-height and collapses the paragraph to 0px.

Clicking a heading selects the paragraph directly after it with nextElementSibling.

JavaScript switches between zero and the stored height. CSS animates the change over half a second.

Each heading controls only its own paragraph, so opening one chapter leaves the others untouched.

🧠 JavaScript Concepts

Concept

Where it appears

DOM selection

document.querySelectorAll() collects headings and paragraphs

Iteration

forEach() sets up each chapter

Event handling

addEventListener('click', ...) responds to a heading click

DOM traversal

nextElementSibling finds the matching paragraph

Custom attributes

setAttribute() and getAttribute() store and retrieve the measured height

Inline styles

style.height controls the expanded and collapsed states

🤖 Building the Sentinel Footer

The biggest layout challenge was keeping the logos aligned with the robots as the image resized. I used the image itself as the coordinate system. Each link has its own --x, --y and --size percentages.

Layer

Role

.socialIcon

Displays the SVG and changes its color and scale

.reflection

Places a pool of colored light over the armor

.atmosphere

Spreads a softer glow into the smoke

The Instagram icon uses two copies of the same SVG path. One is white and the other uses a radial gradient. Crossfading their opacity keeps the outline aligned throughout the transition.

📱 Responsive Design

Viewport width

Layout

Above 1100px

Alternating two-column layouts with a single-row navigation bar

801–1100px

Smaller headings and tighter spacing within both columns

481–800px

Posters above chapters, with the brand above the navigation links

Up to 480px

Three-column navigation grid and compact chapter controls

📂 Project Structure

Path

Contents

index.html

Page markup, embedded CSS and JavaScript

img/

Character posters and footer artwork

fonts/

Local display typeface for titles and navigation

README.md

Project overview and setup instructions

🚀 Getting Started

Download the repository as a ZIP and extract it, or clone it with Git.

git clone https://github.com/manibagherinezhad-ops/Avengers-Doomsday-Archive.git
cd Avengers-Doomsday-Archive

Open index.html in a modern browser that supports native CSS nesting. Keep the img and fonts folders alongside it. No package installation or build step is required.

🎯 What I Practiced

This project gave me a way to practice DOM traversal and event handling while working on a visual design problem. I could reuse the same chapter interaction across all five characters and change the mood of each section through CSS variables.

🔮 Future Improvements

⌨️ Use native buttons with aria-expanded and aria-controls for keyboard-accessible chapters.

📏 Recalculate paragraph heights when fonts load or the viewport changes.

🧭 Highlight the current character in the navigation as the reader scrolls.

👨‍💻 Author

Mani Bagherinezhad · LeMani

UI/UX Designer & Front-End Developer
M.Sc. Student in Computer Science · Soft Computing & Artificial Intelligence





🧑‍🏫 Mentor

Parsa Ghorbanian

Web Design & Front-End Development Mentor





📖 Educational Note

I built this unofficial fan project for front-end practice and my personal portfolio. It is not affiliated with Marvel or Disney. The characters, trademarks, artwork and fonts belong to their respective owners.

⭐ Support

If you enjoyed exploring the archive, consider starring the repository. I’d love to hear which character you’d add next.

Designed and developed by LeMani.

