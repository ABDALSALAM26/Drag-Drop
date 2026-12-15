# Drag-Drop

Move images between two boxes with the HTML5 drag-and-drop API.

## What it does

Two drop zones sit side by side and the right one starts with nine images (`1.jpg` to `9.jpg`). Each image is draggable. Dragging one over either section highlights that section in light blue, and dropping appends the image to it, so images can be moved back and forth.

## Files

- `index.html` — the two sections, the images and the script; the styles are in a `<style>` block

## Tech

HTML, CSS and vanilla JavaScript using the `dragstart`, `dragend`, `dragover`, `dragenter`, `dragleave` and `drop` events. No libraries and no build step.

## Run it

Open `index.html`, or use the live version:
https://abdalsalam26.github.io/Drag-Drop/

## Author

Mohamed Ahmed Abdelsalam Esmail — computer science student at Zagazig University, Egypt.
