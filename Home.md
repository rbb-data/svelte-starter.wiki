> 🚧🚧🚧 **Under construction** 🚧🚧🚧

## Stores

Defined in `src/lib/stores`

Import a store as:

```javascript
import myStore from '$lib/stores/myStore';
```

The store can then be accessed by calling `$myStore`.

### `prefersReducedMotion`

`prefersReducedMotion` is a boolean read-only store that automatically detects whether a user has requested to minimise the amount of non-essential motion. 

If you make use of javascript-controlled animations (like Svelte's `tweened` or `spring`), then please make sure to provide an alternative for users that prefer reduced motion.

## Actions

Defined in `src/lib/actions`

### `use:css`

This action dynamically sets CSS variables. For example:

```svelte
<div use:css={{ 'my-dynamically-set-color': 'steelblue' }}>...</div>
```

sets the CSS variable `--my-dynamically-set-color` to `'steelblue'` on that element. The variable can then be referenced in the style tag like any other CSS variable:

```css
div {
  background-color: var(--my-dynamically-set-color);
}
```

### `use:focus`

This action controls focus on an element.

```svelte
<div use:focus={true}>...</div>
```

sets focus on the element while

```svelte
<div use:focus={false}>...</div>
```

removes focus from the element.

### `use:fuzzysearch`

This action fuzzy searches user input against a given data set. It uses [fuzzysort](https://github.com/farzher/fuzzysort) behind the scenes. Use as:

```svelte
<input
  use:fuzzysearch={{ data }}
  on:search={(e) => console.log('Current suggestions:', e.detail.suggestions)}
  on:result={(e) => console.log('Result:', e.detail.result)}
/>
```

The `data` arugument that is passed to `fuzzysearch` can either be a list of strings, or a list of objects. In case of the latter, you can pass a `key` that the data is then searched on.

Two custom events are dispatched:

- `search` exposes the list of suggestions (a sub-list of `data`)
- `result` exposes the user-selected result (an item in `data`, or null if no suggestion is currently selected)

### `use:pannable`

This action makes an element "pannable". It recognizes when an element is interacted with, tracks a pointer's position, and dispatches three custom events:

- `panstart`: the interaction started (exposes `{ x: number, y: number }`)
- `panmove`: the pointer is being moved (exposes `{ x: number, y: number, dx: number, dy: number }`)
- `panend`: the interaction ended (exposes `{ x: number, y: number }`)

For example:

```svelte
<circle
  use:pannable={{ ignorePointers: ['mouse'] }}
  on:panstart={(e) => console.log('panning started', e.detail)}
  on:panmove={(e) => console.log('pointer is moving...', e.detail)}
  on:panend={(e) => console.log('panning ended', e.detail)}
  r="10"
/>
```

`ignorePointers` allows to ignore interactions from specific pointers.

`pannable.js` also exports an additional function `drag` that makes it easy to make an element draggable. For example:

```svelte
<script>
  import { writable } from 'svelte/store';
  import pannable, { drag } from '$lib/actions/pannable';
  const coords = writable({ x: 0, y: 0 });
</script>

<circle
  cx={$coords.x}
  cy={$coords.y}
  use:pannable
  on:panmove={drag(coords)}
  r="10"
/>
```

`drag` can be configured to move an element along a specified axis or within given bounds (see `src/lib/actions/pannable.ts`). Check out `src/lib/components/demo/DraggableCircle.svelte` to see `pannable` and `drag` in action.

### `use:tooltip`

This action creates and destroys a (tooltip) component on interaction with an element.

```svelte
<script>
  import tooltip from '$lib/actions/tooltip';
  import Tooltip from '...';
</script>

<circle
  use:tooltip={{
    id: 'tooltip',
    Component: Tooltip,
    options: { props: { message: 'Hello world' } },
  }}
  r="10"
/>
```

This renders the `Tooltip` component on hover or touch with props as given in `options.props`.

The initialization `options` are passed to `Component` on creation; see [Svelte's docs](https://svelte.dev/docs#Creating_a_component) for more information. `Component` is rendered into `document.body` by default.

**Note:** `Component` must render an element that is uniquely identified by `id`.

## Components

Defined in `src/lib/components/shared`

### `LocalMap`

`LocalMap` renders a Bing-powered map of Berlin or Brandenburg. Optionally, you can show Berlin's Bezirke or Brandenburg's Kreise on the map. For example:

```svelte
<LocalMap height={400} location="berlin" showDistricts />
```

By default, rbb styles loaded from `src/lib/assets/map-styles/rbb.json` are applied to the Bing layer. Check out [Microsoft's documentation](https://docs.microsoft.com/en-us/bingmaps/styling/map-style-sheet-entries) to define a custom style sheet.

## Headless components

Defined in `src/lib/components/shared/headless`

Headless components are unstyled, higher-order components that "orchestrate" provided content in a specific way. They typically consume other components (either through slots or props) and connect them in useful ways.

**Note:** If you templated this starter, you own these components. If you need a slightly different functionality or the current markup makes it difficult to apply a specific layout, don't be afraid to just directly edit an headless component. They're meant to give you a head start, no need to work around them. :)

A common pattern to style a headless component is to use the global CCS selector. For example:

```svelte
<div class="wrapper">
  <!-- renders an unordered list `ul` with list elements `li` that get the `.active` class if selected -->
  <SomeHeadlessComponent />
</div>

<style>
  .wrapper :global(ul) {
    background-color: aliceblue;
  }

  .wrapper :global(li.active) {
    font-weight: bold;
  }
</style>
```

The `:global` selector essentially allows to opt-out of scoped styling. Using `:global` on its own is dangerous (!) but `.wrapper` makes sure that globally defined styles are only applied within the current component.

### `Search`

`Search` implements an input field that facilitates client-side fuzzy searching. The setup includes a reset and submit button as well as the necessary event management for an accessible search experience. Use as:

```svelte
<Search {data} />
```

As headless components don't control styling, this renders a _browser-styled_ form containing an input field as well as a reset and submit button by default.

**Note:** By default the currently selected suggestion is not highlighted. Setting `highlightSelection` to `true` applies minimal styling to the highlighted selection for debugging purposes (however, this is not meant for production!).

Custom reset und submit buttons can be passed as props:

```svelte
<Search {data}>
  <button slot="reset-button" type="reset">Reset</button>
  <button slot="submit-button" type="reset">Submit</button>
</Search>
```

If you do pass custom buttons, make sure to add the appropriate types, or else the form will not work as expected. If you replace the inside of a button with an icon, then make sure to add an `aria-label` to the button for a11y reasons.

### `Slider`

`Slider` renders a single component at a time and provides the necessary functionality to navigate back and forth through swipe gestures (on touch devices) or mouse clicks (on desktop). Check out its [stories](https://rbb-data.github.io/svelte-starter/?path=/story/core-slider--basic).

`Slider` keeps track of the active slide internally. Binding to this prop is a common pattern. For example:

```svelte
<script>
  import Slide from './Slide.svelte';

  // a list of slide components
  const slides = [..., { component: Slide, props: { ... } }, ...];

  // the index of the visible slide
  let activeIndex;
</script>

<Slider
  {slides}
  prev={(idx) => (idx - 1 >= 0 ? idx - 1 : null)}
  next={(idx) => (idx + 1 <= nSlides - 1 ? idx + 1 : null)}
  bind:activeIndex
/>
```

`prev` and `next` determine the index of the previous and next slide; returning `null` means there is no slide to go to.

### `Svg`

`Svg` is a SVG container that implements a common pattern for sizing charts (check out [Amelia Wattenberger's blog post](https://wattenberger.com/blog/react-and-d3#sizing-responsivity)). Typically, one would bind to the internally managed `boundedWidth` and `boundedHeight`.

### `Tabs`

The `Tabs` component makes content selectable. The active tab is tracked internally and marked by adding the class `.active` (no default styles are applied to the active element however). For example:

```svelte
<script>
const tabs = ['Tab #1', 'Tab #2', 'Tab #3'];
</script>

<Tabs {tabs} let:tab let:active>
  {tab}
</Tabs>
```

`tab` and `active` are both slot props exposed by `Tabs`. `tab` is an element in `tabs` and `active` is true if `tab` is currently selected.

```