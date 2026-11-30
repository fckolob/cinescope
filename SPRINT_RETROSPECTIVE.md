# Sprint Task Report and Retrospective

## Task report

Fixed the search page so the recent-search click handler is registered once,
instead of being added again every time recent searches are rendered.

## Retrospective

- **What went well:** I focused on fixing the repeated event-listener issue while keeping the existing delegated-click functionality.

**What I plan to improve next week:** I will add a test to make sure recent search clicks work correctly and don't trigger the same action more than once when searches are repeated.
