Well, how it works.

If you look at `RenderMgr::update` function, you'll see whole rendering process. Let's go deeper.
* First, we need to clear backbuffer (it's place, where we build result frame). Simple fill it with black color.
* 