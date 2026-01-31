# Welcome to the malle wiki!
**Malle** (*short for **Malleable***) is a **fast, flexible, developer-first** argument parser for **modern JavaScript and Node.js**.

## Installation
- **npm:** `npm install @briklab/malle`
- **pnpm**: `pnpm add @briklab/malle`
- **yarn**: `yarn add @briklab/malle`
- **bun**: `bun add @briklab/malle`

## Quick Start
```jsx
import malle from "malle";
function add(...args) {
const [Number1, Number2, __DidSucceed] = malle({mode:"strict"}).expect({name:"Number1",type:"number"},{name:"Number2",type:"number"}).guess(args)
if(!__DidSucceed)return
return Number1+Number2
}
add(1,2) // 3
```