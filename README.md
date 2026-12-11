<div align="center">

```
██╗  ██╗██╗   ██╗███╗   ███╗ █████╗ ███╗   ██╗████████╗██╗███╗   ███╗███████╗
██║  ██║██║   ██║████╗ ████║██╔══██╗████╗  ██║╚══██╔══╝██║████╗ ████║██╔════╝
███████║██║   ██║██╔████╔██║███████║██╔██╗ ██║   ██║   ██║██╔████╔██║█████╗  
██╔══██║██║   ██║██║╚██╔╝██║██╔══██║██║╚██╗██║   ██║   ██║██║╚██╔╝██║██╔══╝  
██║  ██║╚██████╔╝██║ ╚═╝ ██║██║  ██║██║ ╚████║   ██║   ██║██║ ╚═╝ ██║███████╗
╚═╝  ╚═╝ ╚═════╝ ╚═╝     ╚═╝╚═╝  ╚═╝╚═╝  ╚═══╝   ╚═╝   ╚═╝╚═╝     ╚═╝╚══════╝
```

### ⏱️ Show time the way people actually speak.

A super-lightweight JavaScript library that turns timestamps into friendly, human-readable phrases like **"just now"**, **"5 mins ago"**, or **"yesterday"**.

<br />

[![npm version](https://img.shields.io/npm/v/humantime-js?style=for-the-badge&color=FF6B6B&labelColor=1a1a2e&logo=npm&logoColor=white)](https://www.npmjs.com/package/humantime-js)
[![Bundle size](https://img.shields.io/bundlephobia/minzip/humantime-js?style=for-the-badge&color=4ECDC4&labelColor=1a1a2e)](https://bundlephobia.com/package/humantime-js)
[![Downloads](https://img.shields.io/npm/dm/humantime-js?style=for-the-badge&color=45B7D1&labelColor=1a1a2e)](https://www.npmjs.com/package/humantime-js)
[![Dependencies](https://img.shields.io/badge/dependencies-0-2ea44f?style=for-the-badge&labelColor=1a1a2e)](package.json)
[![License](https://img.shields.io/npm/l/humantime-js?style=for-the-badge&color=FFD93D&labelColor=1a1a2e)](./LICENSE)

<br />

🕐 *"just now"* · 🕒 *"5 mins ago"* · 📅 *"yesterday"* · 🗓️ *"3 weeks ago"*

<br />

[📦 Install](#-installation) •
[🚀 Quick Start](#-quick-start) •
[📜 API](#-api-reference) •
[🧩 Examples](#-examples) •
[🧠 How It Works](#-how-it-works) •
[🛠️ Troubleshooting](#%EF%B8%8F-troubleshooting) •
[🤝 Contributing](#-contributing)

<br />

<img src="assets/banner.png" alt="humantime-js" width="85%" />

</div>

---

## 🤔 Why humantime-js?

A raw timestamp like `2025-03-14T09:26:53Z` is accurate but cold. **"3 hours ago"** is what your users actually want to read.

Most date libraries can do this, but they do a lot more, and you pay for it in bundle size and setup. humantime-js does one job and does it in one function call.

```text
timeAgo(date)  →  "5 mins ago"
```

| | |
|---|---|
| 🪶 **Tiny** | Built to stay under 1 KB minified |
| 🚫 **Zero dependencies** | Nothing extra to install, audit, or update |
| ⚙️ **Universal** | Works in Node.js and all modern browsers |
| 🧠 **Human-friendly** | Output your users can read at a glance |
| 🔌 **Plug and play** | One import, one function, no config |

## 🆚 How it compares

| | humantime-js | General-purpose date libraries |
|---|:---:|:---:|
| 🎯 Focus | Relative time only | Parsing, formatting, math, time zones |
| 🪶 Size | Under 1 KB | Larger, since they do more |
| 🔌 Setup | One function | Often plugins, locales, or config |
| 📅 Full date formatting | ❌ | ✅ |
| 🌍 Time zone handling | ❌ | ✅ |
| 🗣️ Relative time ("5 mins ago") | ✅ | ✅ |

> [!NOTE]
> If you already use a full date library, use its relative-time feature. humantime-js is for projects that only need "time ago" and want to stay small.

## 📦 Installation

```bash
# npm
npm install humantime-js

# yarn
yarn add humantime-js

# pnpm
pnpm add humantime-js
```

## 🚀 Quick Start

```js
import { timeAgo } from 'humantime-js';

const minute = 60 * 1000;
const day = 24 * 60 * minute;

timeAgo(new Date());                        // "just now"
timeAgo(new Date(Date.now() - 3 * minute)); // "3 mins ago"
timeAgo(new Date(Date.now() - day));        // "yesterday"
timeAgo(new Date(Date.now() - 7 * day));    // "1 week ago"
```

That's it. No setup, no config, no plugins.

> [!TIP]
> 💡 Drop it into any UI: feeds, blogs, dashboards, comment sections, notifications, chat messages. Anywhere a timestamp should feel alive.

## 📜 API Reference

### `timeAgo(date: Date): string`

Takes a JavaScript `Date` and returns a human-readable relative time string.

| 📥 Input | 📤 Output |
|---|---|
| `new Date()` | `"just now"` |
| 45 seconds ago | `"just now"` |
| 3 minutes ago | `"3 mins ago"` |
| 1 hour ago | `"1 hour ago"` |
| Yesterday | `"yesterday"` |
| 5 days ago | `"5 days ago"` |
| 2 weeks ago | `"2 weeks ago"` |
| 3 months ago | `"3 months ago"` |

<details>
<summary><b>🔍 Passing something other than a Date</b></summary>

<br />

`timeAgo` expects a `Date`. If your data arrives as an ISO string or a Unix timestamp, convert it first:

```js
// ISO string
timeAgo(new Date('2025-03-14T09:26:53Z'));

// Unix timestamp in milliseconds
timeAgo(new Date(1741944413000));

// Unix timestamp in seconds (multiply by 1000)
timeAgo(new Date(1741944413 * 1000));
```

</details>

## 🧩 Examples

<details open>
<summary><b>⚛️ React</b></summary>

```jsx
import { timeAgo } from 'humantime-js';

function Comment({ text, createdAt }) {
  return (
    <div>
      <p>{text}</p>
      <small>🕒 {timeAgo(new Date(createdAt))}</small>
    </div>
  );
}
```

</details>

<details>
<summary><b>💚 Vue</b></summary>

```vue
<script setup>
import { timeAgo } from 'humantime-js';
const props = defineProps({ createdAt: String });
</script>

<template>
  <small>🕒 {{ timeAgo(new Date(props.createdAt)) }}</small>
</template>
```

</details>

<details>
<summary><b>🟢 Node.js</b></summary>

```js
import { timeAgo } from 'humantime-js';

const lastLogin = new Date('2025-01-01T08:00:00Z');
console.log(`Last login: ${timeAgo(lastLogin)}`);
```

</details>

<details>
<summary><b>🌐 Plain browser (no build step)</b></summary>

```html
<small id="posted"></small>

<script type="module">
  import { timeAgo } from 'https://esm.sh/humantime-js';

  const el = document.getElementById('posted');
  el.textContent = timeAgo(new Date('2025-03-14T09:26:53Z'));
</script>
```

</details>

<details>
<summary><b>🔄 Keeping timestamps fresh</b></summary>

`timeAgo` is a pure function, so re-run it on an interval to keep a live feed up to date:

```js
setInterval(() => {
  el.textContent = timeAgo(new Date(post.createdAt));
}, 60 * 1000);
```

</details>

## 🧠 How It Works

The function measures how far the date is from now and picks the largest sensible unit.

```mermaid
flowchart LR
    A["📥 Date"] --> B["Elapsed time<br/>now − date"]
    B --> C{"How long ago?"}
    C -->|"under 1 min"| D["just now"]
    C -->|"under 1 hour"| E["N mins ago"]
    C -->|"under 1 day"| F["N hours ago"]
    C -->|"about 1 day"| G["yesterday"]
    C -->|"under 1 week"| H["N days ago"]
    C -->|"under 1 month"| I["N weeks ago"]
    C -->|"older"| J["N months ago"]
```

No dependencies, no locale data, and no parsing, so there is almost nothing to ship.

## 🪶 Size

| Package | Dependencies | Format |
|---|:---:|---|
| `humantime-js` | **0** | ESM + CJS *(adjust to your build)* |

Check the live number on [Bundlephobia](https://bundlephobia.com/package/humantime-js).

## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| Output says `NaN` or looks wrong | The input isn't a valid `Date`. Check with `isNaN(date)` and convert strings with `new Date(...)` first |
| Time is off by hours | Unix timestamps in **seconds** need `* 1000` before `new Date(...)` |
| Date shows as "just now" when it shouldn't | Check for a future date or clock skew between your server and the user's device |
| `Cannot use import statement` in Node | Use `"type": "module"` in `package.json`, or the `.mjs` extension |
| Text never updates on screen | `timeAgo` runs once. Re-run it on an interval (see above) |

## 🗺️ Roadmap

- [x] `timeAgo` with just now, minutes, hours, days, weeks, and months
- [x] Zero dependencies
- [x] Node.js and browser support
- [ ] Future dates ("in 5 mins")
- [ ] Accept ISO strings and Unix timestamps directly
- [ ] Years ("2 years ago")
- [ ] Short format ("5m", "2h", "3d")
- [ ] Custom labels and basic locale support
- [ ] TypeScript type definitions

## 🛠️ Build and Test

```bash
npm run build   # 📦 Bundle with Rollup
npm test        # 🧪 Run tests with Jest
```

## 🤝 Contributing

[![GitHub issues](https://img.shields.io/github/issues/KelvCodes/humantime-js?style=flat-square&labelColor=1a1a2e)](https://github.com/KelvCodes/humantime-js/issues)
[![GitHub stars](https://img.shields.io/github/stars/KelvCodes/humantime-js?style=flat-square&labelColor=1a1a2e)](https://github.com/KelvCodes/humantime-js/stargazers)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square&labelColor=1a1a2e)](CONTRIBUTING.md)

Open source, and PRs are welcome.

```bash
git clone https://github.com/KelvCodes/humantime-js.git
cd humantime-js
npm install
npm test
```

- 🐛 **Found a bug?** [Open an issue](https://github.com/KelvCodes/humantime-js/issues) with the input date and the output you got.
- 💡 **Have an idea?** Open a discussion before a PR so we can align first.
- 📝 **Docs unclear?** Docs PRs are always welcome, no issue needed.
- ⭐ **Just want to help?** Star the repo. It matters more than you'd think.

## 📄 License

[MIT](./LICENSE) © 2025 **Agyare Kelvin Yeboah**. Use it, modify it, ship it, and keep the copyright notice.

## 📬 Let's Connect

<div align="center">

[![Email](https://img.shields.io/badge/Email-4285F4?style=for-the-badge&logo=gmail&logoColor=white&labelColor=1a1a2e)](mailto:onlykelvin06@gmail.com)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white&labelColor=1a1a2e)](https://www.instagram.com/_.yo.kelvin/)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white&labelColor=1a1a2e)](https://www.youtube.com/@TechTutor_Tv?sub_confirmation=1)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=1a1a2e)](https://www.linkedin.com/in/kelvin-agyare-yeboah-6728a7301)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white&labelColor=1a1a2e)](https://github.com/KelvCodes)

<br />

**Because your users deserve text that feels natural, not robotic timestamps.** ⏱️

If humantime-js saved you time, [give it a star](https://github.com/KelvCodes/humantime-js/stargazers) ⭐

</div> 
