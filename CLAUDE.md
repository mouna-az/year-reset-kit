# Year Reset kit: setup for Claude

The person wants their own private Year Reset page (year review, reflection, 9×9 mandala chart, vision board) on claude.ai. Speak simply, no jargon. Keep it short.

## Steps
0. Look in `my-photos/` for pictures (JPEG/PNG; ignore the .txt file). If there are none, ask the person once to save 10 to 20 pictures they love from Pinterest into that folder and tell you when it's done, or to say "skip" and add them later with **+ Photos**. Don't pick or download pictures for them.
1. Read the artifacts server's `guide` (topic `pages`) if you haven't this session.
2. Create the artifact from the file `year-reset.html` (served as `index.html`) with `publish_files`, title **Year Reset**, icon `sparkle`. Do not change the page.
3. Declare its capabilities with `declare_capabilities` (use the version from step 2):
   `{"db":{"rules":[{"path":"","read":"admin","write":"admin"}]},"assets":{}}`
   This keeps every answer private to the owner, even if the link is shared.
4. Put the starter quotes on the board with one `db_write` (6 `set` ops, paths `pins/q1` … `pins/q6`). Each doc:
   `{"kind":"quote","text":"…","by":"","tint":<0-4>,"x":<x>,"y":<y>,"r":<tilt>,"z":<n>,"order":<n>}`
   Texts: "Small steps still move you forward." · "Plan softly, show up boldly." · "Calm is a superpower." · "Your future self is cheering for you." · "Done is better than perfect." · "This is the year you stop waiting."
   Positions (x, y in %): (3,4) (40,6) (76,3) (18,48) (55,44) (80,55), with tints 0–4 in turn and small tilts between -4 and 4.
   Then, if `my-photos/` has pictures, add them as described under "Adding photos" below, spread over the board around the quotes.
5. Check with `db_list` on `pins` with `asLevel: "interact"`: it must return nothing (private).
6. Send the person the link. Tell them: start at **Year in review**, add more photos on **Vision board** with **+ Photos**, and try **▶ Play my reset** on the Overview at the end.

## Adding photos
Use this for the pictures in `my-photos/`, and later if they give you more.
Upload them with `upload_asset` (JPEG/PNG, max ~1200 px), then add `pins/<id>` docs with `{"kind":"photo","src":"/_blob/<id>","asset":"<id>","text":"","x":…,"y":…,"r":…,"z":…,"order":…}`. Only use photos the person gives you.

## Later requests
- "Change the years": the person can do it with the **Years** boxes in the menu.
- Never put their answers anywhere else, and never make the page public.
