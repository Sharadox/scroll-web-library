# Changelog

What changed in each version of `@sharadox/scroll-web-library`, newest first.

## 0.7.6

Documentation from its JSDoc: documentation.json, llms.txt and a short README, written by documentation-generate; a shorter agent guide.

## 0.7.5

Uses web-library 0.12.1-development.75, so the Luis Pires Decor sites install one copy of it.

## 0.7.4

Boxes that scroll on their own (long lists, pop-ups) scroll under the wheel instead of the page (Lenis allowNestedScroll).

## 0.7.3

Workflows from git-hub-action-library v0.2.2: npm Trusted Publishing only

## 0.7.2

Smooth scrolling only works while the page moves: between scrolls it rests (it asked for a frame every frame, forever, which kept the browser rebuilding the page) and wakes on the next wheel, touch, scroll or glide, its clock caught up first so the first glide after a rest is as smooth as any. Scrolling looks and feels the same.

## 0.7.1

SmoothScroll no longer imports its page CSS: a global stylesheet imported from a library changed the order Next.js loads a site's styles in (the Sharadox home page moved by 16 pixels in its visual tests). Sites keep those few rules in their own global stylesheet.

## 0.7.0

SmoothScroll brings the page CSS Lenis needs (html.lenis heights, no browser smoothing while it runs, nothing scrolls while stopped), so sites drop their copies; built with library-build so the stylesheet ships; useScrolledPast; current library versions

## 0.6.0

- useScrolledPast: whether the page has scrolled past a point (#26)

## 0.5.1

- Workflows from the shared source (#21)
- Workflows from the shared source (#22)
- Latest Sharadox libraries: web-library ^0.8.0 (#25)

## 0.5.0

- glideIntoView (0.5.0) (#17)

## 0.4.2

- A glide never carries over to the next page (0.4.2) (#15)

## 0.4.1

SectionLink leaves Next.js scrolling on for sections of other pages ("/en#contact"), so they land on the section

## 0.4.0

SectionLink; SmoothScroll handles "#top" (top of the open page) and anchors whose click a Next.js Link already took; next is a peer dependency

## 0.3.1

A finger swipe's step glide starts after the touch event, so smooth scrolling (Lenis) no longer stops it on phones

## 0.3.0

Glide, scroll-steps

## 0.2.0

- Security policy; shared actions 0.1.6 (third-party actions pinned) (#3)
- Links to the page already open scroll to the top (0.2.0) (#5)

## 0.1.1

- American English; engines follows the Node.js LTS (#1)

## 0.1.0

- Start scroll-web-library (0.1.0)
