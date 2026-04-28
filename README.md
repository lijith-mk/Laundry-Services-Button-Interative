# Hamburger Menu (CSS Only)

## About

This task implements a hamburger menu for mobile view using only CSS.

## What I did

* Added a menu button (hamburger icon)
* Hid navigation links in mobile view
* Created a side menu using position: absolute
* Used :focus pseudo class to show menu on click

## How it works

When the button is clicked, it gets focus.
Using CSS selector (.menu-btn:focus + .menu), the menu becomes visible.

## Key learning

* :focus can be used instead of JavaScript for simple interactions
* Sibling selector (+) helps target nearby elements
* position: absolute is useful for overlay menus

## Run

Open index.html and resize to mobile view
