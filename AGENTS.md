# piclaw

## 这是干嘛的

- 这是一个给 `pi` coding agent 用的 Web 界面。
- 左边看 workspace 和任务，中间聊天，右边看文件。
- 浏览历史会话时直接读 session 文件；真正发消息时才启动 AgentSession。

## 怎么跑

```bash
npm run dev:safe
```

- 类型检查：`node_modules/.bin/tsc --noEmit`
- 不要跑 `next dev`
- 不要跑 `next build`

## 主要看哪几个文件

- `components/AppShell.tsx`
  整个页面外壳，管左中右三栏和全局状态
- `components/SessionSidebar.tsx`
  左侧 workspace、任务列表、Explorer
- `components/ChatWindow.tsx`
  会话区和流式消息
- `components/ChatInput.tsx`
  输入框、模型、workspace 切换
- `lib/rpc-manager.ts`
  AgentSession 生命周期
- `lib/session-reader.ts`
  读 session 文件和构建上下文

## 现在的界面规则

- 左侧任务列表按 workspace 分组
- workspace 可以折叠，也可以从 UI 里移除
- Explorer 默认折叠
- 右侧文件预览默认折叠
- 点文件只开 tab，不自动展开右栏
- workspace 切换入口在左侧分组和底部切换器

## 最容易踩坑的地方

- `AppShell` 里的 `activeCwd` 是 workspace 主状态，别搞出两套来源
- `handleCwdChange()` 不能对同一个 cwd 重复触发，不然页面会闪
- `AgentSession.fork()` 后要立刻销毁旧 wrapper，不然 session 会乱
- tool call 显示要走 `lib/normalize.ts`
