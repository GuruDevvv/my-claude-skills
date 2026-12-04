# 12 · Chat-style hero

**What it is:** next to the headline a messenger window plays a short real-looking conversation. The other side "types" (three bouncing dots), messages pop up from below one at a time, the guest's lines are typed into the input first, a booking card with a photo and price arrives, and the chat ends on a question that is itself the call to action.

**Use for:** services sold through a conversation — booking and rentals, concierge, delivery, consultations, clinics, AI assistants, support-led products. **Avoid for:** products with no human or assistant in the loop, luxury pages that need silence, audiences that distrust chat bots (legal, finance), any page where the chat would promise a reply time you can't keep.

**Fits directions:** warm editorial (serif + photo), calm Nordic/natural, playful (bright bubbles), tool/product (assistant UI on a plain panel).

**Build:**
1. Two columns: copy (headline, lede, 2 buttons, facts) and a scene — a tall rounded photo panel with the chat window floating on it (`width:min(392px,88%)`, height `calc(100% - 64px)`, max 640px). Scene height `min(760px, 100svh - nav - 36px)`.
2. Window: header (avatar with an online dot, name, status), a `.feed` (flex column, `overflow:hidden`), an input row with a send button. Bot bubbles light on the left, guest bubbles dark on the right, one corner radius 6px instead of 18px on the speaker's side.
3. **Write the whole finished conversation in the HTML.** The feed defaults to `justify-content:flex-end`, so without scripts the end of the chat (card + final question + reply chips) is what shows. JS reads those nodes as the script, clears the list and plays them.
4. With JS the feed switches to top-anchored; after each append, `translateY(-(listHeight - feedHeight))` with a 0.45 s ease transition slides the history up once it overflows (`.list{flex:none}` or it shrinks instead).
5. Bot turn: a typing bubble for `min(1500, 650 + 9 ms × chars)`, then the message pops `translateY(26px) scale(.85) → none`, 320 ms `cubic-bezier(.34,1.56,.64,1)`, `transform-origin` at the speaker's bottom corner; read pause `520 + 4 ms × chars`.
6. Guest turn: the text types into the input field two characters per 30 ms, then the bubble is sent. If a card's button is waiting ("Hold"), it flips to "Held ✓" with a scale .9→1 bounce right after.
7. The last bot message asks a question with 2 reply chips: the chat ends on an action, not on "thanks".
8. All waits go through one pausable timer: paused while the tab is hidden or the scene is under 25% on screen, so the chat starts only when someone can see it. Without `?preview` the chat stops on its last message and shows a small "Replay" pill; with `?preview` it restarts after 4.2 s.

**Phone:** one column, copy first; the scene becomes a 600px panel under the facts, the window fills it with 14px margins (Replay sits under it); the place label is hidden; bubbles stay 15px.

**Reduced motion:** the script stops early and the full conversation from the HTML stays, bottom-anchored; typing dots don't animate.

**Pitfalls:**
- Starting the script on load wastes it below the fold on phones: gate it on visibility.
- Long messages need longer "typing" and reading time, or the rhythm feels robotic; cap the typing at ~1.5 s or it feels broken.
- A FLIP slide on a bottom-anchored list leaves an odd empty top while the chat is short — anchor to the top and slide only on overflow.
- Text labels on the photo (place name) fail contrast unless they sit on a dark pill.
- Keep the script to 5–7 turns; past ~20 s the visitor has scrolled away.

**Weight:** ~2.5 KB of JS; two photos (~380 KB webp total, one is the card image); GPU light.
