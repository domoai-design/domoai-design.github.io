# 安装与接入（当前版本 v3.4.0）

适用于 Next.js 16（App Router）+ React 19 + Tailwind CSS v4 的项目，只有深色主题。

## 1. 安装

三个包装同一个版本（组件、图标、Token）。不需要 npm 账号，安装包直接从 GitHub 下载；用 npm 的项目把 pnpm add 换成 npm install。

```bash
pnpm add https://github.com/domoai-design/domoai-design-system/releases/download/v3.4.0/domoai-ui-3.4.0.tgz \
  https://github.com/domoai-design/domoai-design-system/releases/download/v3.4.0/domoai-icons-3.4.0.tgz \
  https://github.com/domoai-design/domoai-design-system/releases/download/v3.4.0/domoai-tokens-3.4.0.tgz
pnpm add -D tailwindcss @tailwindcss/postcss
```

## 2. 启用 Tailwind

在项目根目录新建 postcss.config.mjs（已经在用 Tailwind v4 的项目跳过这一步）。

```js
export default { plugins: { "@tailwindcss/postcss": {} } };
```

## 3. 引入样式

app/globals.css 里只写这一行。它已经包含 Tailwind、HeroUI 和 DomoAI 的 Token，不要再写 @import "tailwindcss"。

```css
@import "@domoai/ui/styles.css";
```

## 4. 根布局：字体、深色主题、Toast

字体用 next/font 加载，变量名必须是 --font-sans-loaded / --font-display-loaded / --font-mono-loaded。<html> 加上 dark 类和 data-theme="dark"。

```tsx
// app/layout.tsx
import type { ReactNode } from "react";
import { Host_Grotesk, Instrument_Serif, Roboto_Mono } from "next/font/google";
import { ToastProvider } from "@domoai/ui";
import "./globals.css";

const sans = Host_Grotesk({ subsets: ["latin"], weight: ["400", "500", "700"], variable: "--font-sans-loaded" });
const display = Instrument_Serif({ subsets: ["latin"], weight: "400", variable: "--font-display-loaded" });
const mono = Roboto_Mono({ subsets: ["latin"], variable: "--font-mono-loaded" });

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html lang="en" className={`dark ${sans.variable} ${display.variable} ${mono.variable}`} data-theme="dark">
      <body className="min-h-dvh bg-background text-foreground typo-body-14-400">
        {children}
        <ToastProvider />
      </body>
    </html>
  );
}
```

## 5. 使用组件

组件只从 @domoai/ui 引入，图标从 @domoai/icons 引入；服务端组件里也可以直接 import。颜色、文字、圆角、间距用 Token 类名（见「颜色」「文字」等页面）。

```tsx
import { Button } from "@domoai/ui";
import { CubeLineIcon } from "@domoai/icons";

<Button variant="primary" startIcon={<CubeLineIcon />}>Generate</Button>
```

## 升级

全部版本：https://github.com/domoai-design/domoai-design-system/releases 。升级时把三个链接里的版本号换成新版本，重新执行一次 pnpm add。
