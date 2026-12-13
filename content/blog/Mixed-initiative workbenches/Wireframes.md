---
title: "Mixed-initiative workbenches: wireframes"
date: 2026-12-13
tags: UX, AI, mixed-initiative, workbench
eleventyExcludeFromCollections: true
---
Wireframes for [Mixed-initiative workbenches](/blog/Mixed-initiative%20workbenches/), using a brand kit for a café as the example. Orange marks AI changes that have not been reviewed yet; blue marks routing and focus; violet marks suggestions the AI makes without being asked.

## Desktop and tablet

The tree collapses to an icon rail, the focused page gets the full height, and the page map on the right is the scrollbar for all pages. Locked pages are hatched until earlier pages are complete.

<figure style="text-align:center">

<img src="Workbench.svg" alt="desktop wireframe" width="1440" height="900" style="width:100%;height:auto" eleventy:formats="svg">

</figure>

## Mobile

One page per screen. The global input and the page chat merge into one composer; the chat opens as a half-height sheet so the changed controls stay visible.

<figure style="text-align:center">

<img src="Mobile.svg" alt="mobile page view" width="390" height="844" style="width:45%;height:auto" eleventy:formats="svg">
<img src="Mobile%20chat.svg" alt="mobile page chat sheet" width="390" height="844" style="width:45%;height:auto" eleventy:formats="svg">

</figure>

## Ultrawide

The extra width goes to the page, which lays out its own property editor. The page chat is attached to the page and scrolls with it.

<figure style="text-align:center">

<img src="Ultrawide.svg" alt="ultrawide wireframe" width="2560" height="1080" style="width:100%;height:auto" eleventy:formats="svg">

</figure>

## Interaction states

Routing, multi-page and unclear requests, AI edits shown in the controls, choices an operation needs, history entries and page chat states.

<figure style="text-align:center">

<img src="States.svg" alt="interaction states" width="1440" height="980" style="width:100%;height:auto" eleventy:formats="svg">

</figure>

## Multi-page review

A request that touches several pages becomes a staged change set. Review mode flags the affected pages and walks through them with before and after.

<figure style="text-align:center">

<img src="Review.svg" alt="multi-page review mode" width="1440" height="900" style="width:100%;height:auto" eleventy:formats="svg">

</figure>

## Requested and suggested change sets

A change set the user asked for and one the AI suggests go through the same review, but the review bar says which it is. A requested change set is headed by the prompt as the user typed it. A suggested one is headed by the AI's summary and puts its reason first. It also names what led to it and the chat that made it, either a page chat or the workbench chat. A suggestion is offered in the chat that made it and staged only when the user opens it, as a change set of its own. Both can be discarded, and a discarded suggestion does not come back for the same cause.

<figure style="text-align:center">

<img src="Review%20origins.svg" alt="review bar for a requested change set and for an AI suggestion, and a suggestion offered in a page chat" width="1440" height="800" style="width:100%;height:auto" eleventy:formats="svg">

</figure>

## Wizards

Inline wizards are pages in the stack whose later pages stay locked. Modal wizards are short, all-or-nothing tasks. The window underneath is blocked while one is open, so the global input moves into the modal, scoped to the Use Case operations of the wizard's view.

<figure style="text-align:center">

<img src="Wizards.svg" alt="inline and modal wizards" width="1440" height="1000" style="width:100%;height:auto" eleventy:formats="svg">

</figure>

## History

One history for all pages, from the Undo button to an expanded change set.

<figure style="text-align:center">

<img src="History.svg" alt="history flyout" width="1200" height="780" style="width:100%;height:auto" eleventy:formats="svg">

</figure>
