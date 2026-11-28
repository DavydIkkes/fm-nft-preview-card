# Frontend Mentor - NFT preview card component solution

This is a solution to the [NFT preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/nft-preview-card-component-SbdUL_w0U). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
    - [The challenge](#the-challenge)
    - [Screenshot](#screenshot)
- [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
    - [Useful resources](#useful-resources)
- [Author](#author)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements

### Screenshot

Final result view:
![Resutl view](./images/result_preview.png)

Hover result view:
![Hove result view](./images/hover_result_preview.png)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- BEM methodology
- Mobile-first workflow
- SCSS
- Accesibility

### What I learned

I improved my skills in using BEM and SCSS for layout creation and learned how to properly implement `:hover` effects that apply to an entire element at once. I refactored the SCSS to ensure maximum reusability and a more generalized approach across various selectors.

Overlay layout:
```html
<section class="card__view">
    <img
        src="images/image-equilibrium.jpg"
        alt="A glowing, translucent geometric shape with pink and cyan highlights against a dark blue background."
        class="card__image"
    />
    <div class="card__overlay">
        <img src="./images/icon-view.svg" alt="" />
    </div>
</section>
```

```scss
&__overlay {
        position: absolute;
        inset: 0;
        display: flex;
        justify-content: center;
        align-items: center;

        background-color: hsla(178, 100%, 50%, 0.5);
        opacity: 0;
        transition: opacity 0.3s ease;
    }
```

### Useful resources

- [BEM methodology](https://en.bem.info/methodology/) - BEM (Block, Element, Modifier) is a front-end naming convention and component-based methodology created to keep HTML and CSS modular, reusable, and easy to maintain.

## Author


- Frontend Mentor - [@DavydIkkes](https://www.frontendmentor.io/profile/DavydIkkes)

