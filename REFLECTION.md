\# Reflection



\## What part of the code was most confusing and why?

The most confusing part was tracking how index, frames.length, and cycleCount work together, since the animation advances every timer tick and only increases cycles at the frame boundary.



\## How does the animation help visualize asynchronous behavior?

The loader updates on a timed interval without blocking the page, which makes it clear that the code is running repeatedly over time rather than all at once.



\## What did you change or improve, and what effect did it have?

I added progress output and pause/restart controls, which made the timing and loop control easier to observe. I also added a subtle background change each cycle so the passage of time is visible.

