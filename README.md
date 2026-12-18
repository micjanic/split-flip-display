# Split-flap display

A split-flap board, the kind on train platforms and airport departure boards. The demo opens with a message already set. Type a new one, one character per cell, and press Send Message. Each flap cycles through letters, numbers, and punctuation until it lands on what you typed.

The board is 48 characters. Published as [`@micjanic/split-flap-display`](https://www.npmjs.com/package/@micjanic/split-flap-display).

![Split-flap board reading THIS IS CALLED A SPLIT FLAP DISPLAY, with a Send Message button and character inputs below](screenshot.png)

## Run the demo

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Use the component

```tsx
import SplitFlapDisplay from '@micjanic/split-flap-display'

export function Page() {
  return <SplitFlapDisplay />
}
```

It takes no props. The flap faces are styled in the component. The page layout uses Tailwind utility classes, so a host app needs Tailwind scanning this package or those classes will not apply. Peer dependencies are React 18 and React DOM.
