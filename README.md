# Brave automation research

**What breaks when a script drives a browser.** A write-up of a Windows script that ran searches in Brave on its own.

> [!IMPORTANT]
> **Please read this first**
>
> - This was a research project, built a while ago to find bugs. It isn't a tool or a service.
> - The script isn't published here, on purpose.
> - Don't use automation to earn rewards, inflate ad views or clicks, or distort search results. It can break a site's terms and, in some cases, the law.
> - Only automate accounts, devices and services that you own or have permission to test.
> - This project isn't affiliated with or endorsed by Brave Software. The name is here only to say which browser was used.

![The loop: find the window, check the focus, search, read the page, close the tab](assets/loop.jpg)

## What it did

It ran on Windows 10 in PowerShell 5.1. On each pass it opened a tab, ran a search, scrolled, sometimes opened a result and closed the tab again.

## What broke, and what fixed it

| What went wrong | Why | What fixed it |
|---|---|---|
| Keystrokes went to the wrong window | Windows can quietly refuse when a program asks to come to the front | Check which window is really in front before typing, and stop if that changes |
| Clicks missed their target | Positions were measured from the screen, not from the browser window | Measure from the window itself and allow for display scaling |
| One error ended the whole run | Nothing caught it inside the loop | Handle errors on each pass, wait longer after each one and find the window again |
| Typing turned into garbage | A shortcut failed halfway and left Ctrl held down | Release every modifier key before typing |
| Scrolling did nothing | Arrow keys only scroll when the page has keyboard focus | Send real scroll wheel events |
| Leftover text got into the next search | The same tab was used every time | Open a fresh tab for each search and close it afterwards |
| The browser wouldn't start | The script looked in only one install folder | Check the usual folders, then the registry |

## The lesson

Check the state of the screen before every action. The most common failure was typing into a window that was no longer in front.
