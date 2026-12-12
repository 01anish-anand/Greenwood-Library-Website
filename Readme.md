# Greenwood Public Library Website

A minimal, modern, editorial-style landing page for **Greenwood Public Library**, built exclusively with **HTML5** and **native Tailwind CSS (via CDN)**—with zero external CSS frameworks or custom fonts.

## Project Structure

```text
Anish_Task23/
├── index.html      # Complete responsive landing page with Tailwind CDN & custom keyframe config
└── Readme.md       # Project documentation and implementation overview
```

## Features Implemented

1. **Sticky Minimal Navigation Bar**: Backdrop blur (`backdrop-blur-md`), brand wordmark with an `"Open Sat"` status pill badge, responsive navigation links with animated pseudo-element underlines (`after:w-0 hover:after:w-full`), and a `"Visit Us"` pill CTA button with color inversion on hover.
2. **Editorial Hero Section**: Large light-weight headline typography, dual CTA buttons (`Explore Collection` and `Join Free`), a full-width feature photograph with smooth zoom (`hover:scale-105`), and a 4-column library statistics bar.
3. **Interactive Library Sections Grid**: Responsive 2-column grid of six library wings (`Literary Fiction`, `Children's Pavilion`, `Science`, `Rare Archives`, `Art & Design`, and `Digital Commons`) featuring distinct pastel hover backgrounds and group text color transitions.
4. **Architectural Spaces Gallery**: Responsive 2x2 image showcase with `overflow-hidden`, `rounded-lg`, smooth image zoom on hover (`group-hover:scale-105`), titles, and floor location tags.
5. **Values Bento Grid**: Asymmetrical 6-column bento layout combining a wide `About` introduction card with four benefit cards (`Community`, `40+ Years`, `Events`, and `Digital & Access`) in slate, emerald, amber, rose, and violet/zinc tones.
6. **Editorial About Section**: Multi-column newspaper-style narrative layout powered by Tailwind's CSS column utilities (`columns-1 sm:columns-2`).
7. **Membership Plans Grid**: Responsive 4-column layout featuring an introductory dark info card alongside `Basic`, `Student` (with an absolute-positioned `"Popular"` badge), and `Family` tiers with `brightness-95` image headers.
8. **Reader Testimonial**: Centered editorial quote with author attribution and a circular avatar that transitions from `grayscale` to full color on hover.
9. **Contact Call-To-Action Block**: Rounded `bg-emerald-50` banner displaying the street address, opening hours, `"Get Directions"` button, and direct `mailto:` link.
10. **Upcoming Events Grid**: 4-column blog-style event cards with hover image zoom, dates, and titles.
11. **Multi-Column Footer**: Organized into Brand, Pages, Sections, and Details columns with circular social icon buttons and a top-bordered legal/copyright bar.

## How to Run

1. Extract the `.zip` archive.
2. Open `Anish_Task23/index.html` directly in any modern web browser (internet connection required to load the Tailwind CSS CDN and Unsplash photography).
