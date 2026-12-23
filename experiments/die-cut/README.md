# Die Cut

Eight stickers to put in an interface where you would use a flat icon: an empty state, a card, a row in a list. Each one has the white cut-out border of a real vinyl sticker. Pick one up and throw it, and it keeps the speed of your hand, leans the way it goes and lands with a small pop.

The set shows things from my life: a MacBook Air, a mug, headphones, a globe, a sleepy button, a notebook, the Eiffel tower and an envelope. Each one has two uneven eyes and a mood. The laptop doubts it works, the headphones are annoyed you talked during a song, and the notebook has just been caught. There's no Apple logo on the laptop.

GPT-6.3 Astra drew them through Codex, directly as SVG code. The way they're made comes from the Bauhaus pack of [Winkfold](https://winkfold.akoder.xyz/): one outline as if cut with scissors, one flat color, and a darker edge like thick paper. All the outlines here are new. The drawings sit in `DieCut.tsx` itself, and a sticker saved as its own SVG file weighs between 1.3 and 2.3 KB.

The way you pick them up and throw them came from [Stick It Up](https://x.com/samirande_/status/2119023597406568742) by Sam, a sticker library whose stickers you can drag, tilt and pop. No code or drawing comes from either of them.

## Usage

Copy `DieCut.tsx` and `DieCut.css` into the same folder. React 19 is the only dependency.

```tsx
import { DieCut } from './DieCut'

<DieCut name="mug" />

<DieCut name="notebook" size="lg" tilt />

<div style={{ position: 'relative', height: 320 }}>
  <DieCut name="macbook-air" movable angle={-6} style={{ position: 'absolute', left: 24, top: 40 }} />
</div>
```

| Prop | Values | Default |
| --- | --- | --- |
| `name` | `macbook-air`, `mug`, `headphones`, `globe`, `button`, `notebook`, `eiffel-tower`, `envelope` | required |
| `size` | `sm` (48px), `md` (80px), `lg` (128px) or a number of pixels | `md` |
| `label` | names the sticker for screen readers | none |
| `angle` | resting angle in degrees | `0` |
| `tilt` | leans toward the mouse in 3D on hover | `false` |
| `movable` | can be picked up and thrown inside its parent; includes `tilt` | `false` |
| `still` | no gestures, and the eyes stay as they were drawn | `false` |

Other SVG props go to the `<svg>` element. Without a `label`, a sticker is decoration and screen readers skip it. Give it one when the sticker is the only thing saying what something is.

`stickerSvg(name)` returns a standalone SVG file for a sticker, to paste into Figma or save to disk. It doesn't move. `stickerJsx(name)` returns the JSX line. Below 48px the white border turns to mush, so there is no smaller size.

## How it moves

A movable sticker stays inside its parent element. It grows to 110% when you pick it up, with a slight overshoot, and stops leaning toward the pointer. While you drag it, it follows the pointer exactly and leans up to 14° the way it is moving. Past the edge of the parent it follows less and less, then slides back when you let go.

When you let go, it keeps the pointer's speed and slides to where that speed would carry it, using the decay Apple uses for scrolling. It settles at a slightly different angle each time, and shrinks back to its size as it arrives, with a short squash. Pressing without moving pops it up and back down in place. All of this runs on small hand-written springs, with no animation library, so a sticker you catch mid-flight continues from where it is.

`tilt` leans the sticker up to 12° toward the mouse. It only reacts to a real mouse, since touch fires false hovers on tap.

When a movable sticker has keyboard focus, the arrow keys move it 8px at a time (32px with Shift), with no animation. With `prefers-reduced-motion` turned on, there is no tilt, pop, lean or throw: the sticker follows the pointer and stays where you drop it.

## Their moods

Leave the stickers alone and one of them makes a small gesture: the laptop squints a little more, the button almost falls asleep and catches itself, the envelope lifts its flap to read a line. They take turns, so only one sticker on the page moves at a time, and each one waits at least five seconds before it goes again. The gestures are CSS animations in `DieCut.css`, one per sticker. A sticker of 48px or less makes none, because an icon that moves next to a text gets in the way.

When the mouse comes within about 90px, the pupils turn toward it, and any gesture stops there. A sticker you hold looks at your hand, and one you throw looks where it's going. A finger works too.

Between two gestures nothing runs. When no sticker is on screen, or the tab is hidden, the timer stops as well. With `prefers-reduced-motion`, there are no gestures and the eyes don't move.
