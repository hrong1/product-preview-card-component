# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)

## Overview

### Screenshot

![](./screenshot-mobile.png)
![](./screenshot-desktop.png)

### Links

- Solution URL: [https://github.com/hrong1/product-preview-card-component](https://github.com/hrong1/product-preview-card-component)
- Live Site URL: [https://hrong1.github.io/product-preview-card-component/](https://hrong1.github.io/product-preview-card-component/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I learned

Learned how to develop a web for mobile and desktop, make use mobile-first workflow. Get the mobile version done first. 

```js
@media screen and (min-width: 37.5rem) {

    .item-page {
        width: 40rem;
        display: flex;
        flex-direction: row;
    }

    .content {
        width: 60%;
        height: auto;
    }

    .tag {
        font-size: 1rem;
    }

    .item-title, .new-price{
        font-size: 2.2rem;
    }

    .description {
        margin: 0;
        font-size: 1rem;
    }
}
```
