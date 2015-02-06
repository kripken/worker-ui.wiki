Background
==========

See discussion here https://news.ycombinator.com/item?id=9010680

The idea is that normal web UIs are all on the main thread. But we could run part of it off the main thread, to make things smoother. There are various possible approaches here:

1. Run the application code in a worker, proxy minimal DOM diffs to the main thread, which only responds to those events and nothing more
2. Perform simple layout ourselves in JS, perhaps in another worker, perhaps in high-performance asm.js code

Goals
=====

Discuss and experiment with this stuff.

Feel free to edit this wiki!
