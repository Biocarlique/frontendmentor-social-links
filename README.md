# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
    - [Links](#links)
- [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)

## Overview

### Links

- Solution URL: [Github](https://github.com/Biocarlique/frontendmentor-social-links)
- Live Site URL: [Netlify](https://flourishing-taffy-06d5db.netlify.app/)

## My process

### Built with

- Semantic HTML
- Responsive mobile-first design
- Flexbox
- [Vite](https://vite.dev/) - JS builder
- [TailwindCSS](https://tailwindcss.com/) - CSS library

### What I learned

First of all, I learned that when you use Tailwind, in the _styles.css_ you can write default styles for all of the required elements in the markup.

Then, there are some tricks with fonts: when you declare a font, you can write a range of weights that it's going to use; you can make it to be swapped by the default one when the font hasn't been loaded yet; and then make it a default one in the markup by placing it instead of sans-serif.

Also, I learned about a property called _space-x/y-_, which is useful for creating spaces between <li> elements.

Finally, I learned about a property called _justify-self-center_, that allows you to center an element by writing this property on this very element, and not by trying to justify all elements from the flex container.

```style.css
@layer base {
    html {
        font-size: 14px;
    }

    body {
        @apply text-base text-fm-white;
    }

    li {
        @apply w-full bg-fm-grey-700 rounded-lg p-[0.825rem] hover:cursor-pointer hover:bg-fm-green hover:text-fm-grey-900;
    }

    li p {
        @apply font-semibold;
    }
}

@font-face {
    ...
    font-family: "Inter";
    font-weight: 400 700;
    font-display: swap;
    ...
}

@theme {
    --font-sans: "Inter", sans-serif;
    ...
}
```

```index.html
<ul class="pt-7 flex-col space-y-5">

<img
    src="./src/assets/images/avatar-jessica.jpeg"
    alt="Jessica Randall's avatar"
    class="rounded-full justify-self-center w-25"
/>
```
