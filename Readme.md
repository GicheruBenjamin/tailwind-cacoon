# Tailwind CSS Cacoon

A responsive website template built with Tailwind CSS.

## Steps to see the live demo
1. 
    '''bash
    git clone git@github.com:GicheruBenjamin/tailwind-cacoon.git
    '''
2. 
    '''vscode
    code .
    '''
3.
    '''keyboard
    ctrl + shift + p
    '''
4. 
    '''vscode
    Live Server: Open
    '''

## Features
- Responsive design
- Mobile menu
- Smooth scroll active link highlighting
- Contact form fake submission

---

## 1️⃣ Tailwind CSS Features Used

| Feature | Tailwind Implementation | Purpose in Project |
|---------|-----------------------|------------------|
| **Utility-first classes** | `bg-gray-950`, `text-gray-100`, `p-8`, `mb-6`, etc. | Fast styling without writing custom CSS. |
| **Responsive design** | `md:flex`, `md:hidden`, `md:text-6xl`, `md:grid-cols-3` | Shows/hides elements or changes layout/font sizes based on screen size. |
| **Spacing utilities** | `p-8`, `py-20`, `mb-4`, `space-x-6`, `gap-8` | Controls padding, margin, and gaps between elements. |
| **Color and text utilities** | `text-yellow-400`, `bg-gray-900`, `hover:bg-yellow-400` | Sets background, text, and hover colors for visual hierarchy. |
| **Typography** | `text-3xl`, `font-bold`, `font-extrabold` | Sets headings and paragraph sizes/weights. |
| **Flexbox** | `flex`, `items-center`, `justify-between`, `flex-col` | Layout of navbar, hero section, buttons, and cards. |
| **Grid** | `grid`, `md:grid-cols-3`, `gap-8` | Layout for pricing cards and responsive contact form. |
| **Rounded corners & shadows** | `rounded-2xl`, `rounded-full`, `shadow-lg` | Styling for cards, buttons, and form inputs. |
| **Hover and transition** | `hover:bg-yellow-400`, `hover:scale-105`, `transition` | Adds smooth interactive effects. |
| **Background image & overlay** | `bg-cover`, `bg-center`, inline `style="background-image:..."` with `bg-black/60` overlay | Creates hero section with dark overlay for text readability. |
| **Scroll-smooth** | `scroll-smooth` on `<body>` | Smooth scrolling to sections on nav link click. |
| **Fixed navbar & backdrop blur** | `fixed top-0 w-full backdrop-blur-md` | Stays visible while scrolling, blurred background for premium effect. |
| **Mobile-first menu** | `hidden md:flex` for desktop menu, `md:hidden` for mobile menu | Responsive menu that toggles for small screens. |
| **Max-width container** | `max-w-6xl mx-auto px-6` | Limits content width and centers layout for readability. |
| **Dark theme** | `bg-gray-950`, `text-gray-300` | Consistent dark background with light text. |
| **Brand accent color** | `text-brand-gold`, `bg-brand-gold` | Highlights buttons, headings, and active nav links. |
| **Form styling & focus states** | `border border-gray-700 focus:ring-2 focus:ring-brand-gold` | Styled inputs with focus indicator for accessibility. |

---

## 2️⃣ JavaScript Features Used

| Feature | JS Implementation | Purpose in Project |
|---------|-----------------|-----------------|
| **Mobile menu toggle** | `menuBtn.addEventListener('click', () => mobileMenu.classList.toggle('hidden'))` | Shows or hides mobile menu on hamburger click. |
| **Active nav link on scroll** | Loops over sections with `window.addEventListener('scroll', ...)` to add `text-brand-gold` to the nav link corresponding to the current section | Highlights which section user is currently viewing. |
| **Smooth scroll (anchor links)** | Handled by `scroll-smooth` Tailwind utility; JS complements by active link updates | Smooth in-page navigation. |
| **Contact form submission handling** | `contactForm.addEventListener('submit', e => { e.preventDefault(); alert(...); form.reset(); })` | Prevents default submission, simulates success message, clears form. |
| **DOM selection & class manipulation** | `document.getElementById()`, `querySelectorAll()`, `classList.add/remove/toggle` | Core DOM operations to control menu and active links. |
| **Responsive JS behavior** | JS works together with Tailwind responsive classes (`md:hidden`) | Ensures menu toggle works only when mobile menu exists and is hidden on desktop. |

---

## ✅ Summary

- **Tailwind CSS** handles **all styling, layout, spacing, color, typography, hover/transition, responsive design, and dark theme**.
- **JavaScript** handles **interactivity**, including **mobile menu toggle, active link highlighting, and form submission behavior**.
- Together, they create a **fully responsive, interactive, dark-themed hotel landing page**.

---
