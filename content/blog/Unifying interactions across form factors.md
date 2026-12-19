---
title: Unifying interactions across form factors
date: 2026-12-19
tags: UX, touch, input
---
## Introduction

Laptops with touch screens, tablets with keyboard covers, phones paired with a mouse: many devices now take every kind of input, and their users switch between them within minutes. An application should answer the same request in the same way, whichever input it comes from.

Two requests are easy with a mouse and awkward on touch. *What can I do with this?* is answered by a right click, which opens the context menu. *What is this?* is answered by hovering until a tooltip appears. Touch has neither a second button nor hover, and the platforms chose differently:

*   **iOS, iPadOS and Windows** open the context menu when an element is pressed and held, a *long press* <a href="#Context%20menus%20(Apple)">(Apple, n.d.-a)</a>, <a href="#Contextual%20commanding">(Microsoft, 2026d)</a>. GNOME's former guidelines did the same <a href="#Pointer%20and%20touch%20input%20(GNOME)">(GNOME, 2021)</a>, and GNOME Files still does <a href="#nautilus-list-base">(GNOME, n.d.-b)</a>, although the current guidelines mention the long press only for selecting items <a href="#Selection%20and%20edit%20modes%20(GNOME)">(GNOME, n.d.-a)</a>.
*   **Android** made the long press its gesture for selection in Android 3.0 <a href="#Selection%20(Android%20Design)">(Android Design, ca. 2012)</a>, as Material Design 3 still does <a href="#Selection%20(Material)">(Google, n.d.-a)</a>, although the platform still supports a context menu on it <a href="#Add%20menus%20(Android)">(Android Developers, n.d.-c)</a> and many apps use one. It shows the tooltips of icon buttons on a long press <a href="#Tooltips%20(Android)">(Android Developers, n.d.-a)</a>.
*   **iOS and iPadOS** show no tooltips, not even with a pointer <a href="#UIToolTipInteraction">(Apple, n.d.-g)</a>. Apple points to tips instead <a href="#Offering%20help">(Apple, n.d.-c)</a>.
*   **Windows 11** uses the long press for both <a href="#Touch%20interactions">(Microsoft, 2026a)</a>, <a href="#Tooltips%20(Windows)">(Microsoft, 2026c)</a>.

This article proposes one mapping, chosen by what the user wants rather than by what each input happens to offer, and tries it in a prototype.

## The concept

| Request | Mouse | Touch and pen | Keyboard |
| --- | --- | --- | --- |
| Context menu | Right click | Swipe sideways on the element | Menu key or Shift+F10 |
| Tooltip | Hover | Hold still | Focus |
| Primary action | Click | Tap | Enter or Space |

The speed of a gesture should match the intent behind it. A user who opens a context menu knows what they want, rename or share this file, or soon learns it, and may do so many times a day, so any wait is paid again and again. A user who asks for a tooltip has stopped to learn what an element is for, so a short wait costs them little. A sideways swipe is about as quick as a tap, which makes it the touch equivalent of the right click. A long press needs the finger to rest, as hovering does.

A *double tap* was rejected for the menu. It reads as *do something* rather than *show me what I can do*, and supporting it makes every single tap wait to see whether a second one follows, up to 300 ms on Android <a href="#ViewConfiguration">(Android Open Source Project, n.d.)</a>.

## A long press is a poor default for the context menu

A long press cannot be hurried. UIKit's long-press recognizer waits 500 ms by default <a href="#minimumPressDuration">(Apple, n.d.-b)</a>, and the iOS context menu follows a touch duration setting of Fast or Slow <a href="#Adjust%20how%20iPhone%20responds%20to%20your%20touch">(Apple, n.d.-f)</a>. GTK 4 waits 500 ms <a href="#gtk-long-press-time">(GTK, n.d.)</a>, and Android 400 ms by default since Android 11, 500 ms before <a href="#ViewConfiguration">(Android Open Source Project, n.d.)</a>. A right click opens the menu at once.

That matters because the context menu is meant to be used often. Apple's guidelines say it "helps people quickly access the commands they're most likely to need" <a href="#Context%20menus%20(Apple)">(Apple, n.d.-a)</a>, yet on touch it sits behind the one gesture that cannot be quick.

The wait is measurable. Surale, Matulic and Vogel compared six ways of switching mode on a touch tablet with 36 participants. A long press of 500 ms was "more than twice as slow" as the next fastest technique, and they conclude that "In most cases, long press should be avoided" <a href="#Mode%20switching%20techniques">(Surale et al., 2017)</a>. The task was switching mode rather than opening a menu, but the wait is the same.

Marking menus show which kind of delay works. In Kurtenbach and Buxton's study, the menu appeared around the pointer after a press and wait of 0.33 seconds, and users who knew where an item sat skipped the wait by moving straight toward it, a quick stroke called a mark, on average 3.5 times faster <a href="#Marking%20menus">(Kurtenbach &amp; Buxton, 1994)</a>. Later work found that a longer wait before the menu appears leads users to take the faster way more often <a href="#Longer%20delays">(Lewis, 2019)</a>. The wait is not the problem; a wait with no faster way around it is. On touch, a long press usually has none: the hundredth use waits as long as the first. Microsoft's Windows 8 guidelines also told designers to avoid timed interactions, except those that help users learn, such as a press and hold <a href="#Guidelines%20for%20common%20user%20interactions">(Microsoft, 2013b)</a>.

There are counterpoints. Touch has no second button, and a gesture that does not move cannot be confused with panning. iOS lets users shorten the wait <a href="#Adjust%20how%20iPhone%20responds%20to%20your%20touch">(Apple, n.d.-f)</a>, although few are likely to look for the setting. Nielsen Norman Group advises against putting frequently used actions in context menus at all <a href="#Designing%20effective%20contextual%20menus">(Kaplan, 2025)</a>. Apple's newest guidance, for Macs with touch screens, goes the other way from this article: touch and hold opens the context menu, and touch should not show tooltips <a href="#Pointing%20devices%20(Apple)">(Apple, 2026)</a>. And a swipe is no easier to discover than a long press <a href="#Swhidgets">(Pong &amp; Malacria, 2019)</a>: it saves the wait, not the learning. The claim is therefore not that a long press is unusable, but that it is a poor default, because it makes the wait permanent for the users who open the menu most.

## A long press is a good fit for help

A tooltip is for a user who does not know an element yet. Microsoft describes tips as helping "users understand unknown or unfamiliar objects" <a href="#Tooltips%20and%20infotips">(Microsoft, n.d.-b)</a>, and Nielsen Norman Group calls tooltips a "fail-safe" <a href="#Tooltip%20guidelines">(Kendrick, 2019)</a>.

Help already sits behind a wait. A mouse tooltip appears after the pointer has rested for 0.5 seconds on Windows by default <a href="#Tooltips%20and%20infotips">(Microsoft, n.d.-b)</a>, <a href="#TTM_SETDELAYTIME">(Microsoft, 2024)</a>, the same as the default long press in UIKit. On touch, the long press already shows tooltips on Android <a href="#Tooltips%20(Android)">(Android Developers, n.d.-a)</a>, in Jetpack Compose <a href="#Tooltip%20(Compose)">(Android Developers, n.d.-b)</a>, in WinUI <a href="#Tooltips%20(Windows)">(Microsoft, 2026c)</a> and in Material Design 3, where users "tap and hold the element on mobile" <a href="#Tooltips%20(Material)">(Google, n.d.-c)</a>. Material Design 1 went further: "Long press is not used to display a contextual menu" <a href="#Gestures%20(Material)">(Google, 2014-2016)</a>. Material Design 3 no longer says so, and lets a menu open on "right-click or press-and-hold" <a href="#Menus%20(Material)">(Google, n.d.-b)</a>. Windows 8.1 named the gesture "Press and hold to learn" <a href="#Touch%20(Win32)">(Microsoft, n.d.-a)</a>.

Two caveats. That Windows 8.1 gesture could also show a context menu, or select, so Microsoft did not separate the two requests. And Microsoft's reason for the hover delay is that tips shown sooner "would often be shown inadvertently" <a href="#Tooltips%20and%20infotips">(Microsoft, n.d.-b)</a>, not that learners are slow. Users looking for help are impatient too <a href="#Paradox%20of%20the%20active%20user">(Nielsen, 1998)</a>.

The argument is therefore about who pays for the wait. A user who asks what an element is for has already paused, and pays once for each element they do not know. A user who opens a context menu pays on every use.

## Prior art

Windows 8 came closest, in 2012. It mapped *select* to a right click and to a swipe across an item, and *more information* to a hover and to a press and hold <a href="#How%20users%20interact%20with%20input%20devices">(Microsoft, 2013a)</a>. Its cross-slide gesture selected an item with a short drag across a list, so no timed press was needed <a href="#Guidelines%20for%20cross-slide">(Microsoft, 2013c)</a>. But the commands appeared in a bar at the edge of the screen rather than in a menu at the item, and only in lists that pan one way. Later versions of Windows dropped it.

Swipe actions are common today. Mail and Gmail run an action, such as archive, on a long swipe <a href="#Gmail%20custom%20swipe%20actions">(9to5Google, 2018)</a>, and the Windows swipe control is "an accelerator for context menus" <a href="#Swipe%20(Windows)">(Microsoft, 2026b)</a>. No framework was found that opens an element's whole context menu, the one a right click opens, with a swipe.

## The prototype

The prototype is a UI library and a test application: a list of files with a toolbar and a search box. The application sets its context menus and tooltips as usual, one setting turns the mapping on, and an element can add a command for each swipe direction. The gesture rules live in a recognizer that is independent of any UI framework.

### Swiping for the context menu

A drag within about 34 degrees of horizontal is a swipe, and a steeper one scrolls the list. The row follows the finger and reveals a menu icon. After 40 px the swipe is armed and the row resists, and letting go opens the menu at the finger, as a right click opens it at the pointer. Letting go earlier springs the row back.

<figure style="text-align:center">

<img src="Unifying%20interactions%20across%20form%20factors/Swipe%20peek.png" alt="a file row pulled slightly to the right by a finger, with a menu icon appearing behind it" width="640" height="220" style="width:49%;height:auto">
<img src="Unifying%20interactions%20across%20form%20factors/Swipe%20armed.png" alt="the file row pulled further to the right, outlined, with the menu icon fully shown behind it" width="640" height="220" style="width:49%;height:auto">

<figcaption>A swipe on its way (left), and armed, where letting go opens the menu (right).</figcaption>

</figure>

<figure style="text-align:center">

<img src="Unifying%20interactions%20across%20form%20factors/Swipe%20menu.png" alt="the context menu of the file open next to where the finger let go" width="1000" height="620" style="width:49%;height:auto">
<img src="Unifying%20interactions%20across%20form%20factors/Right%20click%20menu.png" alt="the same context menu, opened by a right click" width="1000" height="620" style="width:49%;height:auto">

<figcaption>The menu opened by a swipe (left) and by a right click (right).</figcaption>

</figure>

### A second stage for swipe actions

Users of Mail and Gmail expect a long swipe to act on the item <a href="#Using%20swipe%20to%20trigger%20contextual%20actions">(Li, 2017)</a>. Past the armed point, the row therefore resists for another 40 px and then follows the finger towards the action, which arms at half the row's width, but at most 160 px. The row fills with the action's color, and letting go runs it. The stop between the two stages keeps a swipe meant for the menu from overshooting into the action.

<figure style="text-align:center">

<img src="Unifying%20interactions%20across%20form%20factors/Long%20swipe%20armed.png" alt="a file row swiped far to the left, revealing a red background with a trash icon" width="640" height="220" style="width:64%;height:auto">

<figcaption>A long swipe to the left, armed to delete.</figcaption>

</figure>

### Holding for help

A finger held still for 500 ms shows the tooltip, placed at least 32 px above the finger so that it is not covered, and kept for 2.5 s after the finger lifts, as on Android. When the element also has a context menu, the tooltip adds a line saying that it can be swiped, so the slow gesture teaches the fast one. An element can also keep the hold for an action of its own, as chat apps copy a message with it. The hold then runs that action, and the tooltip is left to the mouse and the keyboard, so the action should be a shortcut to something a menu also offers.

<figure style="text-align:center">

<img src="Unifying%20interactions%20across%20form%20factors/Hold%20tooltip.png" alt="the tooltip New document shown above a finger held on the New button in the toolbar" width="1000" height="620" style="width:100%;height:auto">

<figcaption>Holding the New button shows its tooltip.</figcaption>

</figure>

<figure style="text-align:center">

<img src="Unifying%20interactions%20across%20form%20factors/Phone%20swipe%20menu.png" alt="a phone-sized window with the context menu of a file opened by a swipe" width="390" height="780" style="width:40%;height:auto">

<img src="Unifying%20interactions%20across%20form%20factors/Phone%20hold%20tooltip.png" alt="a phone-sized window with the tooltip Spreadsheet, 24 KB, Swipe sideways for actions shown above a held file icon" width="390" height="780" style="width:40%;height:auto">

<figcaption>On a phone: the menu by a swipe, and a tooltip by a hold, with the line that teaches the swipe.</figcaption>

</figure>

Text boxes keep their own touch behavior: a tap places the caret, a double tap selects a word, and handles adjust the selection. Only the hold and the swipe change, as on any other element.

<figure style="text-align:center">

<img src="Unifying%20interactions%20across%20form%20factors/Text%20box%20hold%20tooltip.png" alt="the tooltip of the search box shown above a finger held on it" width="1000" height="620" style="width:100%;height:auto">

<figcaption>A hold on the search box shows its tooltip rather than selecting a word.</figcaption>

</figure>

### Selecting several

Android starts selecting several items with a long press <a href="#Selection%20(Material)">(Google, n.d.-a)</a>, the gesture that the mapping gives to help. Material Design 3 also allows a shortcut, such as tapping an item's avatar <a href="#Selection%20(Material)">(Google, n.d.-a)</a>, and the prototype uses it: a tap on a file's icon, or *Select* in the file's menu, starts selecting. From then on a tap adds or removes a file, the icons of selected files turn into check marks, and selecting ends when the last file is let go. A tap on a row still selects that file alone, and a hold on the icon still shows its tooltip. iOS and iPadOS start selecting differently, with an Edit or Select button <a href="#Lists%20and%20tables">(Apple, n.d.-d)</a> or a two-finger drag across a list <a href="#Selecting%20multiple%20items%20with%20a%20two-finger%20pan%20gesture">(Apple, n.d.-e)</a>, so the mapping takes nothing from selection there.

<figure style="text-align:center">

<img src="Unifying%20interactions%20across%20form%20factors/Select%20several.png" alt="three files selected, their icons replaced by check marks, after a tap on the first file's icon" width="1000" height="620" style="width:100%;height:auto">

<figcaption>A tap on an icon starts selecting; then each tap adds a file.</figcaption>

</figure>

### Two modes

Since the mapping changes what a long press does, it is a choice that can be made for a window or a part of it:

*   **Platform** - The platform's behavior: a long press opens the context menu, and touch shows no tooltips. Long swipe actions still work, since the platform has no gesture of its own for them.
*   **Unified** - The mapping of this article: touch asks as the mouse does.

The prototype was tried on an Android phone and tablet in a browser, and on a Surface Pro with touch and a mouse. 108 automated tests drive the recognizer and the test application with simulated touch, pen, mouse and keyboard input, and rendered the screenshots, where a gray circle marks the finger. The library is part of [Sundew.Xaml](https://github.com/sundews/Sundew.Xaml), as the Sundew.Xaml.Interactions.Avalonia package, and its tester has the demo.

## Risks and open questions

*   **Accessibility** - The Web Content Accessibility Guidelines (WCAG) require, in success criterion 2.5.1, that anything done with a path-based gesture such as a swipe can also be done with a single pointer without a path <a href="#Understanding%20SC%202.5.1">(W3C, 2026a)</a>. In the Platform mode, the long press is that alternative. In the Unified mode it shows help instead, so the menu needs another route, such as a *More* button. The working draft of WCAG 3 goes further and counts a press and hold as a complex pointer input <a href="#WCAG%203.0">(W3C, 2026b)</a>, which would make such a route necessary in both modes, for help too. Screen readers use swipes themselves, so the menu must also be exposed to them as an action.
*   **Expectations** - Users who expect a long press to open the menu, or on Android to start selecting, get a tooltip in the Unified mode. Its line about swiping helps, but only once they have seen it.
*   **Conflicting gestures** - A sideways swipe competes with horizontal scrolling, carousels, sliders, the system's back gesture and dragging. Elements can opt out, but content that pans both ways, such as a map, needs another answer.
*   **Measurement** - No study was found that compares a long press with a swipe for opening a context menu. The prototype logs how long each request takes, which could be the start of one.

## Conclusion

Gestures can be mapped by intent: a fast one for the context menu, which users open to act, and a slow one for help, which they ask for to learn. On touch, that is a sideways swipe for the menu and a long press for the tooltip, the reverse of what most platforms do. The prototype shows that the mapping can be added without changing an application's menus or tooltips, next to the platform's own behavior. The next step is to measure it: how much faster users reach their commands, and how quickly users used to the long press adapt.

## References

<a id="Gmail%20custom%20swipe%20actions"></a>
Gmail for Android adds custom swipe actions  
9to5Google (2018). Gmail for Android adds custom swipe actions. <https://9to5google.com/2018/06/08/gmail-android-custom-swipe-actions/>

<a id="Selection%20(Android%20Design)"></a>
Selection (Android Design)  
Android Design (ca. 2012). Selection. Android Design guide (archived copy of 15 February 2014). <https://web.archive.org/web/20140215112638/http://developer.android.com/design/patterns/selection.html>

<a id="Tooltips%20(Android)"></a>
Tooltips (Android)  
Android Developers (n.d.-a). Tooltips. <https://developer.android.com/develop/ui/views/components/tooltips>

<a id="Tooltip%20(Compose)"></a>
Tooltip (Compose)  
Android Developers (n.d.-b). Tooltip. Jetpack Compose. <https://developer.android.com/develop/ui/compose/components/tooltip>

<a id="Add%20menus%20(Android)"></a>
Add menus (Android)  
Android Developers (n.d.-c). Add menus. Views. <https://developer.android.com/develop/ui/views/components/menus>

<a id="ViewConfiguration"></a>
ViewConfiguration  
Android Open Source Project (n.d.). ViewConfiguration.java. <https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/java/android/view/ViewConfiguration.java>

<a id="Context%20menus%20(Apple)"></a>
Context menus (Apple)  
Apple (n.d.-a). Context menus. Human Interface Guidelines. <https://developer.apple.com/design/human-interface-guidelines/context-menus>

<a id="minimumPressDuration"></a>
minimumPressDuration  
Apple (n.d.-b). minimumPressDuration. UIKit documentation. <https://developer.apple.com/documentation/uikit/uilongpressgesturerecognizer/minimumpressduration>

<a id="Offering%20help"></a>
Offering help  
Apple (n.d.-c). Offering help. Human Interface Guidelines. <https://developer.apple.com/design/human-interface-guidelines/offering-help>

<a id="Lists%20and%20tables"></a>
Lists and tables  
Apple (n.d.-d). Lists and tables. Human Interface Guidelines. <https://developer.apple.com/design/human-interface-guidelines/lists-and-tables>

<a id="Selecting%20multiple%20items%20with%20a%20two-finger%20pan%20gesture"></a>
Selecting multiple items with a two-finger pan gesture  
Apple (n.d.-e). Selecting multiple items with a two-finger pan gesture. UIKit documentation. <https://developer.apple.com/documentation/uikit/selecting-multiple-items-with-a-two-finger-pan-gesture>

<a id="Adjust%20how%20iPhone%20responds%20to%20your%20touch"></a>
Adjust how iPhone responds to your touch  
Apple (n.d.-f). Adjust how iPhone responds to your touch. iPhone User Guide. <https://support.apple.com/guide/iphone/adjust-how-iphone-responds-to-your-touch-iph77bcdd132/ios>

<a id="UIToolTipInteraction"></a>
UIToolTipInteraction  
Apple (n.d.-g). UIToolTipInteraction. UIKit documentation. <https://developer.apple.com/documentation/uikit/uitooltipinteraction>

<a id="Pointing%20devices%20(Apple)"></a>
Pointing devices (Apple)  
Apple (2026). Pointing devices. Human Interface Guidelines (updated 28 October 2026). <https://developer.apple.com/design/human-interface-guidelines/pointing-devices>

<a id="Pointer%20and%20touch%20input%20(GNOME)"></a>
Pointer and touch input (GNOME)  
GNOME (2021). Pointer and touch input. Former GNOME Human Interface Guidelines (gnome-devel-docs 40.3). <https://sources.debian.org/src/gnome-devel-docs/40.3-1/hig/C/pointer-and-touch-input.page>

<a id="Selection%20and%20edit%20modes%20(GNOME)"></a>
Selection and edit modes (GNOME)  
GNOME (n.d.-a). Selection & Edit Modes. GNOME Human Interface Guidelines. <https://developer.gnome.org/hig/patterns/containers/selection-mode.html>

<a id="nautilus-list-base"></a>
nautilus-list-base.c  
GNOME (n.d.-b). nautilus-list-base.c. GNOME Files source code, main branch. <https://gitlab.gnome.org/GNOME/nautilus/-/blob/main/src/nautilus-list-base.c>

<a id="Gestures%20(Material)"></a>
Gestures (Material)  
Google (2014-2016). Gestures. Material Design 1. <https://m1.material.io/patterns/gestures.html>

<a id="Selection%20(Material)"></a>
Selection (Material)  
Google (n.d.-a). Selection. Material Design 3. <https://m3.material.io/foundations/interaction/selection>

<a id="Menus%20(Material)"></a>
Menus (Material)  
Google (n.d.-b). Menus: guidelines. Material Design 3. <https://m3.material.io/components/menus/guidelines>

<a id="Tooltips%20(Material)"></a>
Tooltips (Material)  
Google (n.d.-c). Tooltips: guidelines. Material Design 3. <https://m3.material.io/components/tooltips/guidelines>

<a id="gtk-long-press-time"></a>
gtk-long-press-time  
GTK (n.d.). Gtk.Settings:gtk-long-press-time. GTK 4 API reference. <https://docs.gtk.org/gtk4/property.Settings.gtk-long-press-time.html>

<a id="Designing%20effective%20contextual%20menus"></a>
Designing effective contextual menus  
Kaplan, K. (2025). Designing Effective Contextual Menus: 10 Guidelines. Nielsen Norman Group. <https://www.nngroup.com/articles/contextual-menus-guidelines/>

<a id="Tooltip%20guidelines"></a>
Tooltip guidelines  
Kendrick, A. (2019). Tooltip Guidelines. Nielsen Norman Group. <https://www.nngroup.com/articles/tooltip-guidelines/>

<a id="Marking%20menus"></a>
Marking menus  
Kurtenbach, G. & Buxton, W. (1994). User Learning and Performance with Marking Menus. In Proceedings of the SIGCHI Conference on Human Factors in Computing Systems (CHI '94), 258–264. ACM. <https://billbuxton.com/MMUserLearn.html>

<a id="Longer%20delays"></a>
Longer delays  
Lewis, B. (2019). Longer Delays in Rehearsal-based Interfaces Increase Expert Use. Master's thesis, University of Waterloo. <http://hdl.handle.net/10012/14854>

<a id="Using%20swipe%20to%20trigger%20contextual%20actions"></a>
Using swipe to trigger contextual actions  
Li, A. (2017). Using Swipe to Trigger Contextual Actions. Nielsen Norman Group. <https://www.nngroup.com/articles/contextual-swipe/>

<a id="How%20users%20interact%20with%20input%20devices"></a>
How users interact with input devices  
Microsoft (2013a). How users interact with input devices (Windows 8.1). <https://learn.microsoft.com/en-us/previous-versions/windows/apps/dn297197(v=win.10)>

<a id="Guidelines%20for%20common%20user%20interactions"></a>
Guidelines for common user interactions  
Microsoft (2013b). Guidelines for common user interactions (Windows 8). <https://learn.microsoft.com/en-us/previous-versions/windows/jj883702(v=win.10)>

<a id="Guidelines%20for%20cross-slide"></a>
Guidelines for cross-slide  
Microsoft (2013c). Guidelines for cross-slide. <https://learn.microsoft.com/en-us/previous-versions/windows/jj883703(v=win.10)>

<a id="Touch%20interactions"></a>
Touch interactions  
Microsoft (2026a). Touch interactions. Windows apps. <https://learn.microsoft.com/en-us/windows/apps/develop/input/touch-interactions>

<a id="Swipe%20(Windows)"></a>
Swipe (Windows)  
Microsoft (2026b). Swipe. Windows apps. <https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/swipe>

<a id="Tooltips%20(Windows)"></a>
Tooltips (Windows)  
Microsoft (2026c). Tooltips. Windows apps. <https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/tooltips>

<a id="Contextual%20commanding"></a>
Contextual commanding  
Microsoft (2026d). Contextual commanding. Windows apps. <https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/collection-commanding>

<a id="Touch%20(Win32)"></a>
Touch (Win32)  
Microsoft (n.d.-a). Touch. Windows desktop app UX guidelines. <https://learn.microsoft.com/en-us/windows/win32/uxguide/inter-touch>

<a id="Tooltips%20and%20infotips"></a>
Tooltips and infotips  
Microsoft (n.d.-b). Tooltips and Infotips. Windows desktop app UX guidelines. <https://learn.microsoft.com/en-us/windows/win32/uxguide/ctrl-tooltips-and-infotips>

<a id="TTM_SETDELAYTIME"></a>
TTM_SETDELAYTIME  
Microsoft (2024). TTM_SETDELAYTIME message. Win32 API reference. <https://learn.microsoft.com/en-us/windows/win32/controls/ttm-setdelaytime>

<a id="Paradox%20of%20the%20active%20user"></a>
Paradox of the active user  
Nielsen, J. (1998). Paradox of the Active User. Nielsen Norman Group. <https://www.nngroup.com/articles/paradox-of-the-active-user/>

<a id="Swhidgets"></a>
Swhidgets  
Pong, N. K. C. & Malacria, S. (2019). Awareness, Usage and Discovery of Swipe-revealed Hidden Widgets in iOS. In Proceedings of the 2019 ACM International Conference on Interactive Surfaces and Spaces (ISS '19), 193–204. ACM. <https://doi.org/10.1145/3343055.3359713>

<a id="Mode%20switching%20techniques"></a>
Mode switching techniques  
Surale, H. B., Matulic, F. & Vogel, D. (2017). Experimental Analysis of Mode Switching Techniques in Touch-based User Interfaces. In Proceedings of the 2017 CHI Conference on Human Factors in Computing Systems (CHI '17). ACM. <https://doi.org/10.1145/3025453.3025865>

<a id="Understanding%20SC%202.5.1"></a>
Understanding SC 2.5.1  
W3C (2026a). Understanding SC 2.5.1: Pointer Gestures. WCAG 2.2 (updated 10 August 2026). <https://www.w3.org/WAI/WCAG22/Understanding/pointer-gestures>

<a id="WCAG%203.0"></a>
WCAG 3.0  
W3C (2026b). W3C Accessibility Guidelines (WCAG) 3.0. W3C Working Draft, 10 September 2026. <https://www.w3.org/TR/wcag-3.0/>
