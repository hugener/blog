---
title: Mixed-initiative workbenches
date: 2026-12-13
tags: UX, AI, mixed-initiative, workbench
---
## Introduction

### Workbench applications

Some applications guide the user through a fixed sequence of steps, as a wizard does. Others hand the user a set of tools and let them move freely around whatever they are creating, such as image editors, word processors and IDEs. This article calls the latter *workbench applications*, borrowing the term from Eclipse, whose workbench window is the top-level window that holds the views and editors <a href="#Workbench%20under%20the%20covers">(Eclipse Foundation, n.d.)</a>. In Cooper's terms these are *sovereign* applications: the user's main tool, kept open for hours at a time, so its users learn it and its design can favor regular use over first use. The opposite is a *transient* application, such as a calculator or a file dialog, which does one job and goes away <a href="#About%20Face">(Cooper et al., 2014)</a>.

### Mixed-initiative

Horvitz describes mixed-initiative user interfaces as "an elegant coupling of automated services with direct manipulation" <a href="#Principles%20of%20Mixed-Initiative">(Horvitz, 1999)</a>. This article explores how AI, in the form of a language model, can be coupled to a workbench where the user already works through explicit controls, so that the application supports AI as a first-class citizen rather than as an add-on.

In Horvitz's sense, either side may take the initiative. In other words, the AI may also start an interaction, for example by suggesting a change, without applying that change on its own. Most of the concept below is driven by the user, who asks and then reviews what the AI did. The AI takes the initiative through suggestions, which go through the same review as the user's own requests, but are clearly marked as coming from the AI.

## The concept

In the wireframes, the layout has a navigation tree on the left, a vertical stack of pages in the middle and a single input at the bottom. Using a brand kit for a café as an example, the pages could be *Logo*, *Colors* and *Typography*. The pages do not have to be stacked, though. An image editor might have a single page with its canvas and tools, and that page would still have its own page chat. The wireframes show the pages in a snapping page stack, which is described [further down](#the-snapping-page-stack). Four ideas tie the concept together:

*   **Each page publishes its capabilities as tools** - The page chat can do what the page's buttons and sliders do, as well as tasks that have no control. The page chat for *Colors* can change a hue, but not a font.
*   **Each page owns its chat** - A page keeps its own conversation, shown inside the page on narrow screens and beside it on wide ones.
*   **One global input routes to the right pages** - A request starts at the page of the selected control, or else at the focused page. While the user types, a classifier matches the request against the Use Case operations of every page, and a chip on the input shows the pages the request is likely to affect. The starting page gives the classifier context: a request that could mean the starting page or other pages, such as *make it warmer* typed on *Colors*, is taken to mean the starting page, unless it names a wider scope, as *make everything warmer* does. The chip is only an indicator, not a picker. Nothing runs until the request is sent, so if the chip does not show the expected pages, the user can rephrase the request first. Once sent, the request is passed on to the pages the chip shows. While *use a rounder font for the headings* is typed on *Colors*, for example, the chip already shows *Typography*, and that is where the request goes. When the classifier cannot tell which page is meant, the chip says so. Once the request is sent, the workbench chat, a chat at the root of the navigation tree that is described [further down](#questions-that-span-pages), asks which page is meant instead of picking one. This follows the guideline to scope services when in doubt <a href="#Guidelines%20for%20Human-AI">(Amershi et al., 2019)</a>. Wherever the request ends up, the changes are staged and only take effect once the user has accepted them.
*   **One undo history** - Chat edits and control edits share one undo history, and each entry is labeled with where it came from.

<figure style="text-align:center">

<img src="Mixed-initiative%20workbenches/Workbench.svg" alt="wireframe of a mixed-initiative workbench" width="1440" height="900" style="width:100%;height:auto" eleventy:formats="svg">

</figure>

More wireframes, covering mobile, ultrawide, review mode, suggestions, wizards and history, are on a [separate page](/blog/Mixed-initiative%20workbenches/Wireframes/).

Beaudouin-Lafon's instrumental interaction gives this a theoretical footing. In that model, instruments mediate between the user and domain objects, and an instrument is the reification of one or more commands. The model was framed for graphical interfaces, but applied to the workbench, the page chat is another instrument acting on the same domain objects as the sliders <a href="#Instrumental%20interaction">(Beaudouin-Lafon, 2000)</a>.

## Building on the Application API

[Revisiting the test automation pyramid](/blog/Revisiting%20the%20test%20automation%20pyramid/) proposed an application whose Use Case layer, called the Application API here, offers Use Case operations, while the ViewModels offer UI steps that pass them through or transform them. Generated metadata links UI steps, Use Case operations and Automation-IDs, so the same tests can run in Use Case mode or UI mode. Three rules keep the Use Case layer and the UI layer independent. First, the Use Case layer does not depend on the UI layer at runtime. Second, only the UI layer may open dialogs, navigate or take focus, and never in reaction to the Use Case layer. Third, Use Case operations take every choice as input instead of asking through the UI.

The aim is to let the application support AI as a first-class citizen, next to the user and the tests for quality assurance. The concept fits well with an event-driven application, where every Use Case operation that changes the state is recorded as an event and the application state can be rebuilt from those events. Use Case operations that only read the state, called query operations here, change nothing and are therefore not recorded as events, although the log described below still lists them. The workbench builds on this as follows:

*   **The page chat calls the Application API** - The page chat calls Use Case operations directly, as the test runner does in Use Case mode, while the user works through the UI steps of the page. Because of the rules above, the page chat is never blocked by a dialog and never takes over the screen. When a Use Case operation needs a choice from the user, for example whether to overwrite an existing file, the page chat asks for it in the conversation before calling the operation.
*   **Routing by capability** - The classifier matches a request against the descriptions of the Use Case operations, so a request can be passed on to the pages the fitting operations belong to, instead of guessing from page names.
*   **Available operations follow the application state** - Use Case operations can come and go as the application state changes. An operation whose preconditions do not hold is not available, whoever calls it. When none of a page's operations are available, the page can be shown as locked.
*   **Visible and testable AI edits** - The View updates in the same way as for any other change and marks the controls whose values changed, and the metadata provides their page and Automation-IDs. Every Use Case operation from every origin also goes into one log, together with the messages, so a session, conversations included, can be replayed as a test in Use Case mode.
*   **One history at the Use Case level** - The history records Use Case operations, so edits from controls, the page chat and external agents share it. When the application is event-driven, undoing an earlier change does not need an inverse operation, as long as its effects stay in the application state. Instead, the state can be rolled back to before that change and rolled forward again without it. An operation with effects outside the application, such as overwriting a file, still needs an inverse operation or cannot be undone. The undo itself is recorded in the log, so the log stays append-only and a replay ends in the same state.
*   **MCP for external agents** - The same Use Case operation descriptions can generate a Model Context Protocol (MCP) server, through which an external agent calls those operations on the running application. Its edits appear on the page and in the history like any other.

This works best when Use Case operations express intent, as in a task-based UI, where commands name the user's task rather than the data it changes <a href="#Task%20Based%20User%20Interface">(Young, 2010)</a>. The workbench itself does not need to be task-based. UI steps can stay fine-grained, such as *set hue*, while several of them map to one Use Case operation, such as *adjust palette*, and some Use Case operations, such as *make palette warmer*, have no control at all.

Use Case operations are not always as coarse as a prompt, though, so one prompt often leads to several of them, and a high-level prompt such as *make everything warmer* can touch operations on several pages. A history entry therefore holds every operation a prompt led to, so that they can be undone at once. Since Use Case operations are all that the page chat and external agents see, they also become the shared vocabulary: the page chat uses them in its replies, routing matches requests against them, history entries list them by name, and tests use the same terms.

<figure style="text-align:center">

<img src="Mixed-initiative%20workbenches/One%20API%20four%20ways%20in.svg" alt="One API, four ways in: the user reaches the Application API through the View and its UI steps; the page chat, external agents over MCP and the test runner in Use Case mode call its Use Case operations directly; the test runner in UI mode drives the View" width="1440" height="920" style="width:100%;height:auto" eleventy:formats="svg">

</figure>

## Requests that span pages

A request such as *make everything warmer* touches several pages (*Colors*, *Typography* and *Logo*), and each page owns its chat. The request could be split into one request per page, or kept whole with only the answer split. The workbench keeps the request whole:

*   **The request is stored once** - A request to several pages is stored once, exactly as written, and shown in each page's chat together with the pages it went to. Rewriting it into one request per page would show the AI's paraphrase as if the user had written it, hide a wrong split, and replay the paraphrase instead of what the user typed.
*   **Each page does its part** - Each page chat only sees its own page's Use Case operations, so each does its part of the same request, or says that there is nothing to change on its page. A page the request was passed on to gets the same request, not a rewritten one, and the page where it started does its own part, if it has one, and shows a short note with a link to the other pages. The user does not pick or confirm the pages the chip shows: sending the request runs it on them. If the chip was wrong, an extra page says that there is nothing to change on it or stages changes that the user rejects in review, and a missed page can be reached with a follow-up while the change set is staged. The review bar shows every page the change set touches, and the user confirms the change set there.
*   **One change set** - The Use Case operations from all those pages belong to one change set. It stays staged, shown but not yet applied, until it is accepted, and it appears as one entry in the history. While it is staged, the workbench is in review mode: a review bar at the top shows the request and leads through the pages it touches, each of those pages is flagged and shows its changes with before and after values, and the user accepts or rejects each change before applying the change set or discarding it.
*   **One log with several views** - Every message and Use Case operation goes into one append-only log, with its origin, the pages it applies to and its change set. A page chat is the log filtered to that page. The merged view is the log itself, with each request shown once and the page replies beneath it, and the replayable session is simply the log as it stands. Keeping a copy per page instead would require the same identifiers to merge the copies back together, as well as the original text to show what the user typed.
*   **Follow-ups and dependencies** - The classifier also takes the conversation into account, so a follow-up such as *a bit less*, which fits no Use Case operation by itself, goes to the page whose change it refers to, stays in that page's chat, and amends the change set while it is staged. When one page's part depends on another's, such as a headline color that should match the new primary, the page chats run in stack order once the request is sent, whichever page it started on, and each sees what is already staged. A dependency that points up the stack, such as a logo that loses contrast against the new primary, is not seen this way, and is instead raised as a [suggestion](#suggestions) once the change set is staged.

## Questions that span pages

A question such as *how does the kit look in dark mode?* also concerns two pages, *Colors* and *Typography*, but here splitting the answer does not work. Colors knows the palette and Typography knows the type styles, but neither knows what a dark mode is, so the answer belongs to neither page:

*   **The workbench chat reads every page but changes none** - The workbench itself has a chat, at the root of the navigation tree. It may call the query operations of every page, but no operation that changes a page, so it answers questions, asks which page is meant when the classifier cannot tell and then passes the request on to the page the user chose, and suggests changes for the page chats to make. Edits need to be scoped so that they stay attributable and reviewable. Queries have no side effects, and therefore do not need to be scoped.
*   **The answer is kept at the root** - A question about several pages, or any question asked while the workbench is selected, goes to the workbench chat, and the chip shows *Workbench*. Its answer names the pages it read, and each of those pages shows a one-line link to it instead of a copy. On ultrawide screens the workbench chat sits beside the pages, and elsewhere it opens over them. A change request typed while the workbench is selected still goes to the pages the chip shows.
*   **Use Case operations tell questions from changes** - A request is a question when every Use Case operation the classifier matches it to is a query. A question about one page goes to that page's chat, and a request for a change still goes to the page chats, which do their parts in one change set.
*   **Missing pages are pointed out** - When no page's Use Case operations fit a request, the chip shows *Workbench* rather than *Unclear*, and the workbench chat points out the missing page. If no page has dark colors, the workbench chat says so and shows how the current palette and type look on a dark background, instead of making up a dark palette. A dark mode would be a change, so the workbench chat suggests adding a *Dark mode* page, which then owns its own chat. In other words, a question about something without a page is also a sign that a page is missing.
*   **Conversation and history show the same log** - The workbench chat is the merged view of the log described above, so it shows the whole conversation, with each request once and the replies of the pages and the workbench beneath it. The history only shows changes, one entry per change set with its undo, since questions change nothing, and each entry links to the conversation that made it.

## Suggestions

So far, the user has always started the interaction. In a mixed-initiative workbench, the AI may also take the initiative and suggest a change, for example when a new primary color leaves the logo with too little contrast. A suggestion goes through the same review as a request, but it has to be clear that it comes from the AI and not from a prompt by the user:

*   **Marked as a suggestion** - The review bar marks a change set either as the user's request or as an AI suggestion. A request is headed by the prompt exactly as the user typed it. Since a suggestion is not based on a prompt by the user, it is headed by a summary written by the AI, together with the reason for it and the chat that made it, either a page chat or the workbench chat.
*   **Offered before it is staged** - A suggestion first appears in the chat that made it, and is only staged when the user opens it for review. It is always a change set of its own, so accepting a request never accepts a suggestion along with it.
*   **Both can be discarded** - Requests and suggestions can both be discarded from the review bar. A discarded suggestion is logged and is not raised again for the same cause.

The [wireframes](/blog/Mixed-initiative%20workbenches/Wireframes/#requested-and-suggested-change-sets) show both cases.

## Measured against Horvitz's principles

Horvitz lists twelve principles for mixed-initiative user interfaces <a href="#Principles%20of%20Mixed-Initiative">(Horvitz, 1999)</a>. Eight of them map onto the concept:

| Principle | In the workbench |
|---|---|
| Developing significant value-added automation | The page chat can call Use Case operations that no control triggers, such as *make palette warmer*. |
| Employing dialog to resolve key uncertainties | When a Use Case operation needs a choice from the user, the page chat asks for it in the conversation first. When it is unclear which page a request is meant for, the workbench chat asks which page is meant before any page acts on it. |
| Allowing efficient direct invocation and termination | Each page has a chat, one input reaches every page, a staged change set only takes effect when it is accepted, and requests and suggestions can be discarded from the review bar. |
| Minimizing the cost of poor guesses about action and timing | Before a request is sent, the chip shows the pages it is likely to affect. Once it is sent, its changes stay staged as one change set, changed controls are marked, one earlier change can be undone on its own, and a suggestion is only staged when the user opens it. |
| Scoping precision of service to match uncertainty, variation in goals | When no page covers a question, the workbench chat shows what the existing pages can tell, such as the current palette and type on a dark background, instead of making up a dark palette, and suggests adding the missing page. A page chat only sees its page's Use Case operations, and the workbench chat may read every page but change none. |
| Providing mechanisms for efficient agent-user collaboration to refine results | A follow-up amends the change set while it is staged, and review mode shows the pages it touches. |
| Maintaining working memory of recent interactions | Every page keeps its own chat, and one append-only log records every message and Use Case operation. |
| Continuing to learn by observing | Only in a simple form: a discarded suggestion is not raised again for the same cause. Learning from what the user accepts and discards is left open. |

The remaining four are about the AI judging when and whether to take the initiative: considering uncertainty about the user's goals, considering the user's attention in the timing of services, inferring the ideal action from costs, benefits and uncertainties, and behaving in socially appropriate ways. Suggestions are where these come into play, and this article leaves them open.

## The snapping page stack

The concept does not require the pages to be stacked, but a stack suits workbenches with many pages, since all pages stay in one scrollable column and the navigation tree follows along. The wireframes use a control that this article calls a *snapping page stack*: one scrollable column of pages that always comes to rest on a page. A pager shows one page at a time and switches between them, while a document scrolls freely. A snapping page stack keeps all pages in one column with a real scrollbar, but every scroll ends on a page:

*   **One step moves one page** - A wheel notch, Page Down or a touchpad swipe moves to the next page, animated, and lands it at the top. The scrollbar can still be dragged freely and settles on the nearest page when released.
*   **Tall pages are scrolled through** - A page taller than the window is read from top to bottom before the stack moves on, and entering it from below shows its end first.
*   **Only nearby pages need to be live** - With many pages, the stack can create controls only for the pages near the current one, while the rest keep a measured or estimated height. When an estimate turns out to be wrong, the page at the top stays where it is. With few pages, every page can simply stay live.
*   **The navigation follows** - The current page and the selection in the navigation tree stay in step, so selecting a page scrolls to it and scrolling selects it.
*   **Nested scrolling is a choice** - A list or a chat inside a page gets the wheel first. At its end, the wheel either moves on to the next page or, with chaining turned off, stops there. If the wheel just stopped there, the page stack would look broken, so the inner scrollbar shows the user why the stack is not scrolling. The end it reached lights up and its thumb squashes against that end, more with each push, and the effect fades once the user stops scrolling. The content itself does not move.

Each of these features exists somewhere, but this article has not found them combined. Compose's vertical pager realizes pages lazily and has nested-scroll rules, but gives every page the same height, by default the height of the viewport, so one page cannot be taller than the others <a href="#Pager%20in%20Compose">(Android Developers, n.d.)</a>. CSS scroll snapping allows snap areas larger than the viewport, but leaves the size of a wheel step to the browser <a href="#CSS%20Scroll%20Snap">(Rakow et al., 2021)</a>. Full-page scrolling libraries also page by wheel and key by taking over native scrolling. fullPage.js, for example, offers a real scrollbar, scrolling inside sections taller than the window, and elements that keep normal scrolling as options, but scrolling inside tall sections requires the real scrollbar to be turned off <a href="#fullPage.js">(Trigo, n.d.)</a>. The snapping page stack also takes over native scrolling, and therefore shares the risk that makes scrolljacking disorienting <a href="#Scrolljacking%20101">(Paul, 2023)</a>. It reduces that risk by keeping a real scrollbar that can be dragged freely, while also scrolling through tall pages normally and letting lists and chats inside a page take the wheel first. Overscroll feedback, such as GTK's overshoot indication <a href="#Gtk.ScrolledWindow">(GTK, n.d.)</a>, shows when content is pulled beyond its end, as part of its touch support. The snapping page stack instead shows its feedback on the inner scrollbar, including for a wheel, where the user would otherwise expect the stack to move on.

## What is new

Letting AI make the same edits as an application's controls is now common in office suites, design tools and IDEs. So are selection-scoped inline edits, an assistant side panel and per-change review. Notebook tools come closest to this concept, with a stack of cells, a global agent and prompts scoped to a cell.

What does not appear to exist yet is the combination: a persistent chat owned by each page, a global input that routes into those chats, each page's Use Case operations as that page's toolset, and one history shared by controls, page chats and external agents.

## Open questions

*   **Undoing a change that later operations depend on** - Rolling forward without an undone change works as long as no later operation depends on it. A later operation that does depend on it may then fail its preconditions, and whether it should be dropped as well or shown to the user requires further investigation.
*   **Showing AI edits** - Users can only undo changes they notice. Marking changed controls and keeping the old value visible seems essential.
*   **Wizards** - Should a guided flow be a set of pages in the stack, with later pages locked until earlier ones are complete, or a modal overlay? If it is modal, only the user opens it, and the page chat calls the Use Case operation behind it instead. While it is open, the modal blocks the window underneath, so the global input moves into it, scoped to the Use Case operations of the wizard's view.
*   **Prompts vs. controls** - Frequently used prompts could become buttons. DirectGPT found that direct-manipulation principles made users faster with fewer and shorter prompts <a href="#DirectGPT">(Masson et al., 2024)</a>.

## Conclusion

This article has presented the mixed-initiative workbench, which treats the chat as one more instrument next to the existing controls rather than as a replacement for them. Built on an Application API, the workbench lets the user, the page chat, external agents and the tests share the same Use Case operations and one history. A first prototype is shown in the video below, but its chats are not connected to an AI yet. The next step is to connect them to an AI through the Application API, built around one rule: whatever a control can do, the page chat can do through the same Use Case operations, and both end up in the same history. Future work should investigate when the AI should make suggestions, which is where the remaining principles of Horvitz come in.

The video shows the snapping page stack and how the chip on the input shows where a request will go while it is typed, also when it is unclear. It then shows how requests and questions that span pages are recorded, and the log behind the chats and the history. Its chats reply with placeholders, and the history lists the requests in place of Use Case operations, without undo. In place of a classifier, the prototype matches keywords: each page lists a few words that stand in for its Use Case operations. Since a missing keyword does not show that no page's Use Case operations fit, a request that matches no page stays on the focused page, or goes to the workbench chat when the workbench is selected.

<figure style="text-align:center">

<video src="Demo.mp4" poster="Demo%20poster.png" controls preload="metadata" width="1920" height="1080" style="width:100%;height:auto"></video>

</figure>

## References

<a id="Workbench%20under%20the%20covers"></a>
Workbench under the covers  
Eclipse Foundation (n.d.). Workbench under the covers. Platform Plug-in Developer Guide. <https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.isv/guide/workbench_structure.htm>

<a id="About%20Face"></a>
About Face  
Cooper, A., Reimann, R., Cronin, D. & Noessel, C. (2014). About Face: The Essentials of Interaction Design (4th ed.). Wiley.

<a id="Principles%20of%20Mixed-Initiative"></a>
Principles of Mixed-Initiative User Interfaces  
Horvitz, E. (1999). Principles of Mixed-Initiative User Interfaces. In Proceedings of the SIGCHI Conference on Human Factors in Computing Systems (CHI '99), 159–166. ACM. <https://doi.org/10.1145/302979.303030> (PDF: <https://www.erichorvitz.com/chi99horvitz.pdf>)

<a id="Instrumental%20interaction"></a>
Instrumental interaction  
Beaudouin-Lafon, M. (2000). Instrumental interaction: an interaction model for designing post-WIMP user interfaces. In Proceedings of the SIGCHI Conference on Human Factors in Computing Systems (CHI '00), 446–453. ACM. <https://doi.org/10.1145/332040.332473> (paper page: <https://perso.lisn.upsaclay.fr/mbl/papers/CHI2000/>)

<a id="Pager%20in%20Compose"></a>
Pager in Compose  
Android Developers (n.d.). Pager in Compose. Jetpack Compose guides. <https://developer.android.com/develop/ui/compose/layouts/pager> (API reference: <https://developer.android.com/reference/kotlin/androidx/compose/foundation/pager/VerticalPager.composable>)

<a id="CSS%20Scroll%20Snap"></a>
CSS Scroll Snap  
Rakow, M., Rossi, J., Atkins-Bittner, T. & Etemad, E. J. (2021). CSS Scroll Snap Module Level 1. W3C Candidate Recommendation Snapshot, 11 March 2021. <https://www.w3.org/TR/css-scroll-snap-1/>

<a id="fullPage.js"></a>
fullPage.js  
Trigo, Á. (n.d.). fullPage.js. GitHub. <https://github.com/alvarotrigo/fullPage.js>

<a id="Scrolljacking%20101"></a>
Scrolljacking 101  
Paul, S. (2023). Scrolljacking 101. Nielsen Norman Group. <https://www.nngroup.com/articles/scrolljacking-101/>

<a id="Gtk.ScrolledWindow"></a>
Gtk.ScrolledWindow  
GTK (n.d.). Gtk.ScrolledWindow. GTK 4 API reference. <https://docs.gtk.org/gtk4/class.ScrolledWindow.html>

<a id="Task%20Based%20User%20Interface"></a>
Task Based User Interface  
Young, G. (2010). Task Based User Interface. In CQRS Documents, 9–16. <https://cqrs.wordpress.com/wp-content/uploads/2010/11/cqrs_documents.pdf>

<a id="Guidelines%20for%20Human-AI"></a>
Guidelines for Human-AI Interaction  
Amershi, S. et al. (2019). Guidelines for Human-AI Interaction. In Proceedings of CHI 2019. ACM. <https://doi.org/10.1145/3290605.3300233>

<a id="DirectGPT"></a>
DirectGPT  
Masson, D., Malacria, S., Casiez, G. & Vogel, D. (2024). DirectGPT: A Direct Manipulation Interface to Interact with Large Language Models. In Proceedings of the CHI Conference on Human Factors in Computing Systems (CHI '24). ACM. <https://doi.org/10.1145/3613904.3642462> (preprint: <https://arxiv.org/abs/2310.03691>)
