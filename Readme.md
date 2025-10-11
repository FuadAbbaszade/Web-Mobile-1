# My Personal Website

**By Fuad Abbaszada**

This is my personal website that I built for my web development class. It's basically an online portfolio where I can show my education, schedule, and some photos. The main goal of this project was to learn CSS styling and different layout techniques.

---

## What This Website Is About

I made this website to practice what we've been learning in class. It has:
- Info about my education at ADA University
- My weekly schedule (spoiler: lots of ML training and video games)
- A contact form so people can reach me
- A photo gallery
- Some different layout examples using Float, Flexbox, and Grid

---

## What I Actually Did

### The CSS Styling Part

First, I created a main stylesheet called `style.css` and linked it to all my pages. I used the Poppins font from Google Fonts because it looks clean and modern.

For the design, I went with a purple gradient background (I think it looks pretty cool). The body is centered and takes up 90% of the browser width so it's not too stretched on big screens.

Some specific things I did:
- Made my profile picture circular (200px normally, 220px when you hover over it - I added a little rotation effect too)
- Styled the horizontal lines to be dotted and centered
- Made the tables look way better with hover effects
- Customized the lists with a little arrow icon before each item
- Styled all the form inputs with focus effects (they turn purple when you click on them)

I also used some CSS pseudo-classes like `:hover` and `:focus`, and pseudo-elements like `::before` and `::after` to add those little decorative touches.

### The Layout Experiments

This part was honestly the most interesting. I had to make three different versions of my schedule page using three different CSS techniques:

**Float Layout** - This is the old-school way of doing layouts. It works but you have to be careful with the clearfix stuff or everything breaks. I floated the columns side by side.

**Flexbox Layout** - This one was much easier to work with. It's really good for layouts that go in one direction (either rows or columns). The schedule columns flex and resize nicely.

**Grid Layout** - This is the newest method and probably the most powerful. You can control both rows and columns at the same time. It made the schedule layout really precise.

Honestly, Grid was my favorite but Flexbox is also super useful for simpler stuff.

### Navigation Bar

I made a navigation bar that sticks to the top when you scroll down. It has hover effects so the links light up when you mouse over them. The current page you're on is highlighted in a different color so you know where you are.

### Photo Gallery

Added a gallery page with 6 photos. On desktop, they show up 3 per row, but on mobile phones they stack vertically (1 per row). I used media queries to make this responsive - basically the layout changes when the screen gets smaller than 768px.

### Bootstrap Version

For the Bootstrap part, I recreated my homepage using Bootstrap 5. I used their navbar, cards, buttons, and grid system. 

**What was easier with Bootstrap:**
- You don't have to write as much custom CSS
- The grid system works right out of the box
- Everything is already responsive
- The components look professional without much effort

**What was harder:**
- Sometimes you want to style something differently but Bootstrap has its own way
- The file size is bigger compared to just writing minimal CSS
- You have to learn all their class names
- Sometimes I wanted more control but the framework was limiting

Overall Bootstrap is good for quick projects, but I actually enjoyed writing custom CSS more because I had complete control.

---

## What I Learned

### CSS Stuff

I got way better at understanding how CSS actually works. Before this project, I didn't really get the difference between Flexbox and Grid, but now I know when to use each one. 

Float layouts are kind of outdated but it's good to know how they work since you might see them in older code. Flexbox is amazing for navigation bars and card layouts. Grid is perfect when you need precise control over rows AND columns.

### Responsive Design

I learned how to use media queries properly. The main breakpoint I used was 768px - that's typically where you switch from desktop to mobile view. Making the site look good on both desktop and phones was harder than I expected.

### The Bootstrap Experience

Bootstrap definitely speeds things up. You can build a decent-looking website pretty fast. But the tradeoff is you lose some flexibility. For a real personal project, I'd probably use custom CSS. For a quick prototype or client work where you need fast results, Bootstrap makes sense.

---

## Files in This Project

```
project/
├── index.html                 (main homepage)
├── index-bootstrap.html       (Bootstrap version of homepage)
├── education.html             
├── schedule.html              
├── schedule-float.html        (Float layout demo)
├── schedule-flexbox.html      (Flexbox layout demo)
├── schedule-grid.html         (Grid layout demo)
├── gallery.html               
├── contact.html               
├── questionnaire.html         
├── style.css                  (main styles)
├── layout-float.css           
├── layout-flexbox.css         
├── layout-grid.css            
└── images/                    (my photos)
```

---

## Technologies I Used

- HTML5
- CSS3 (Flexbox, Grid, transitions, media queries)
- Bootstrap 5
- Google Fonts (Poppins)

---

## How to View It

The site is hosted on GitHub Pages. You can check it out at: [will add link here]

If you want to deploy your own:
1. Push everything to a GitHub repo
2. Go to Settings > Pages
3. Choose your main branch
4. GitHub will give you a link to your live site

---

## Design Choices I Made

I went with a purple gradient (from #667eea to #764ba2) because I wanted something modern but not too flashy. Used Poppins font throughout because it's clean and readable. Added subtle hover effects and animations to make things feel more interactive.

The navigation sticks to the top because I hate losing the menu when scrolling down on long pages.

---

## Things I Want to Add Later

- A dark mode toggle (everyone loves dark mode)
- More JavaScript interactions
- Maybe a projects section to show my coding work
- Better animations
- Actual form submission that works (right now it just uses mailto which is pretty basic)

---

## Final Thoughts

This project took a while but I learned a lot. The hardest part was getting all three layout versions to look different and work properly. Debugging CSS can be annoying but using browser dev tools (F12) helped a ton.

Overall pretty happy with how it turned out. It's not perfect but it shows what I learned in the course.

---

**Contact:** fuadabbaszade600@gmail.com  
**GitHub:** [FuadAbbaszade](https://github.com/FuadAbbaszade)

---

*Last updated: October 2025*