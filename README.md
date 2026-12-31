# Emerald 9 Tower E – 3D View

An interactive 3D walkthrough of a two-bedroom condo unit at Emerald 9, Tower E. It turns a 2D floor plan into a model you can explore in the browser, with a minimal Japandi interior designed for one person.

There is nothing to install. The whole project is one HTML file.

## Why I made this

A floor plan shows where the walls are, but not how the home will feel. I built this to test layouts, colours and finishes before renovating, and to have something clear to show contractors.

## Features

- **Overview and top view:** turn, zoom and look down on the whole unit
- **Walk-through mode:** explore every room at eye level
- **Two furniture layouts:** *Idea* (my design) and *Original* (based on the floor plan)
- **Six wall paint colours**, applied to every painted wall
- **Six floor finishes:** natural oak, honey oak, herringbone, cream stone, greige stone and soft cement
- **One button to open or close all doors and windows**, with animation
- **Low walls** option to see inside more easily
- **Hide buttons** option for a clear view, useful on a phone
- Works on desktop and mobile

## The design

| Area | Highlights |
|---|---|
| Living | Two-seater sofa, floating cabinet with soft lighting, mountain painting |
| Dining | Wall-attached table for two |
| Kitchen | Compact layout with a fridge, sink and single induction cooker, closed off by matt polycarbonate sliding panels |
| Master bedroom | Queen bed, full-height wardrobe with a wide open shelf |
| Bedroom 2 | Left empty for flexible use |
| Bathroom | Large backlit mirror, floating vanity with drawers, stone-look and sage green tiles, push-out window |
| Outside | Two air conditioner units on the A/C ledge |

Overall size on the plan: 6.01 m × 8.09 m.

## How to use

| Action | Desktop | Mobile |
|---|---|---|
| Turn the model | Drag | Drag |
| Zoom | Scroll | Pinch |
| Go to a room | Room buttons at the bottom | Room buttons at the bottom |
| Look around in a room | Drag | Drag |
| Walk | Arrow keys or WASD | On-screen arrows |

## Run it

1. Download or clone this repository.
2. Open `index.html` in a modern browser with WebGL turned on.

You need an internet connection, because the 3D library and font load from a CDN.

To put it online with GitHub Pages, go to **Settings → Pages**, choose **Deploy from a branch**, then select your main branch and the root folder.

## Built with

- HTML, CSS and JavaScript, with no build step
- [Three.js](https://threejs.org/) 0.180.0
- Textures and the painting are drawn in code, so there are no image files

Built with the help of Claude by Anthropic.

## Please note

- Room sizes are scaled from a floor plan image, so they are approximate. The ceiling height (2.8 m) and window heights are assumptions.
- Measure on site before you renovate or buy furniture.
- This is a personal project. It is not affiliated with or endorsed by the developer of Emerald 9.
