# v2 technology and engine direction

Status: mixed, see the marker on each section. Nothing here is implemented.

## Platform and language

Status: decided (by the owner, 2026-11-08)

- Version 2 is a graphical **point-and-click** adventure: verbs, inventory,
  clickable scenes and dialogue choices. Look, story and characters are our
  own; only the mechanics of the genre are borrowed.
- **Pure C++20**, engine included. No C idioms (`setjmp`, `malloc`, `char *`
  buffers).
- The front end starts with **Dear ImGui**, which the owner knows from C++,
  and moves more and more towards **pure SDL** along the way.
- The **game rules are settled first**, then the world/script format, then
  the shape of the code.

## Front end details

Status: idea (proposed by Claude, not confirmed)

- SDL3 rather than SDL2, with ImGui's `imgui_impl_sdl3` and
  `imgui_impl_sdlrenderer3` backends, so SDL owns window, input and rendering
  from the start.
- Three stages: (1) ImGui draws everything, as a prototype; (2) scene, sprites
  and hover text are drawn with SDL; (3) ImGui remains as a developer overlay
  (state inspector, click-area editor, world reload).
- Keep the code that talks to the engine separate from the drawing code, so
  replacing ImGui doesn't touch game logic.
- A browser build through emscripten stays possible. It would also help when
  working over remote shells, where a desktop window isn't available.
- Placeholder graphics first. Real art is expected to be the largest cost.
- C++20 modules are left out for now because tool support is uneven.

## Engine interface

Status: idea (proposed by Claude, not confirmed)

The v1 engine prints text. A graphical front end needs to ask for state
instead: visible objects and their positions, exits, which verbs apply to an
object, the current dialogue options. After an action, the engine reports what
happened (said X, moved to Y, picked up Z) and the front end decides how to
show it.

## v1 decisions that clash with v2

Status: open. The owner wants the software slimmed down, but hasn't decided
what goes; the rules come first.

1. **Text parser as the main input** (tokenizer, synonyms, noun resolution):
   a click already identifies the verb and the object.
2. **LLM fallback hook** (`fallback_parse`): not needed without free text.
3. **Text output from the engine**, wrapped at 78 columns: belongs in the
   front end.
4. **Game rules hard-coded in the engine**: darkness and the grue, English
   messages, the verb list, 12 compass directions, scoring.
5. **Line-based world format**: v2 needs images, positions and dialogue trees.
   A structured format such as JSON or TOML may fit better.
6. **Extras**: terminal front end, CPack/.deb packaging, Doxygen. Keep or drop?

## Considered and not chosen

Status: dropped

- **raylib**: simple and covers the needs, but the owner has experience with
  Dear ImGui and wants to end up on SDL.
- **Free-text play with an LLM or embedding matcher**: explored for the text
  version, see `docs/scenes-proposal.md`. Point-and-click was chosen instead.
