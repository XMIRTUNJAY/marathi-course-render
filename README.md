# marathi-course-render

GitHub Actions render farm for the Learn Marathi A1→B2 course decks
(built by the Bol Marathi engine's `scripts/course_deck.py`).

Per deck, the bundle carries the finished HyperFrames project
(`<DECK>/hf/`), its timed narration mix (`<DECK>/audio/mix.wav`), and
`plan.json`. The workflow renders each deck as parallel ~100s segments
(`tools/segment.py`, greedy packing at block boundaries), concatenates
losslessly, muxes the mix, and uploads one artifact per deck.

Daily flow (local, after `course_deck.py --audio --build` for the deck):

    python tools/gh_render.py render-many --source-root <engine>/longform/course L27-D1 L27-D2 ...

That syncs the decks into this repo, pushes, dispatches one workflow
run per deck, waits, downloads each `out/<DECK>.mp4` back into the
engine deck folder, ffprobe-verifies duration/streams, and deletes
every GitHub artifact of each run (storage stays at zero).

Audio is pre-generated locally on purpose: edge-tts rejects GitHub
runner IPs. Deck masters then feed the engine's compilation assembly
(`course_assemble.py`) as before.
