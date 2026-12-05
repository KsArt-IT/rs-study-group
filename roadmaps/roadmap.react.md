# Роадмап: React

> Теги: roadmap, React, React 19, компоненты, JSX, props, state, хуки, hooks, useState, useEffect, useContext, useMemo, useCallback, кастомные хуки, React Router, state management, Zustand, Redux Toolkit, TanStack Query, формы, React Hook Form, тестирование, Server Components, React Compiler, Feature-Sliced Design, что учить по React
> Основа: roadmap.sh (React), itbooster.ru — Ulbi TV (React) + дополнения. Проверено 2026-10-24.

## Определение

React — библиотека для построения пользовательских интерфейсов из компонентов. UI описывается декларативно как функция от состояния (`UI = f(state)`), React сам вычисляет минимальные изменения DOM (reconciliation). Самый популярный инструмент фронтенда; основа [Next.js](roadmap.nextjs.md) и React Native.

## Зачем / когда использовать

- Перед React — Beginner и Intermediate темы [JavaScript](roadmap.javascript.md). [TypeScript](roadmap.typescript.md) — параллельно.
- Альтернативы: Vue (тоже хороший первый выбор), Angular, Svelte, Solid — в этой базе не разбираются.
- Классовые компоненты устарели, но встречаются в старом коде — достаточно уметь их читать.

## Основное

### 1. Старт и компоненты

- [ ] **J** Создание проекта — Vite (`pnpm create vite`) — см. [настройку репозитория](../b.tools/tools.0-project-setup.md), проверенный рецепт — [Vite + React + TS](../4.react/react.recipe-vite-ts.md).
- [ ] **J** JSX — выражения, атрибуты (`className`, `htmlFor`), фрагменты.
- [ ] **J** Функциональные компоненты, props, `children`, композиция, дерево компонентов.
- [ ] **J** Классовые компоненты — только знать *(опц.)*.
- [ ] **J** Состояние — `useState`; props vs state; однонаправленный поток данных.
- [ ] **J** Обработка событий.
- [ ] **J** Условный рендеринг, списки и ключи (`key`) — почему не индекс.
- [ ] **J** React DevTools.

### 2. Эффекты, рефы, формы

- [ ] **J** `useEffect` — побочные эффекты, массив зависимостей, cleanup; «You Might Not Need an Effect».
- [ ] **J** Жизненный цикл компонента — монтирование, обновление, размонтирование.
- [ ] **J** `useRef` — доступ к DOM, хранение значения без ререндера; ref как prop (React 19).
- [ ] **J** Контролируемые и неконтролируемые компоненты, работа с формами — [react.forms](../4.react/react.forms.md).
- [ ] **J** Кастомные хуки — вынос логики, правила хуков.
- [ ] **J** `useReducer` — сложное состояние.

### 3. Стили и навигация

- [ ] **J** Стилизация — Tailwind CSS + `cn()`, CSS Modules; styled-components — в легаси — [react.styling](../4.react/react.styling.md).
- [ ] **J** UI-библиотеки — shadcn/ui (на Base UI / Radix), headless-компоненты; MUI, Mantine, Chakra UI *(опц.)*; Storybook *(опц.)* — [react.ui-libraries](../4.react/react.ui-libraries.md).
- [ ] **J** Роутинг — React Router: маршруты, `Outlet`, навигация, параметры — [react.routing](../4.react/react.routing.md); TanStack Router *(опц.)*.
- [ ] **M** Роутер как слой данных — `loader`, `action`, `<Form>`, lazy-маршруты — [react.routing-data](../4.react/react.routing-data.md).
- [ ] **J** Приватные маршруты и авторизация — guard, возврат после входа, истёкший токен — [react.auth-routes](../4.react/react.auth-routes.md).
- [ ] **J** Доступность — семантика, `label` + `useId`, фокус при навигации, `jsx-a11y` — [react.accessibility](../4.react/react.accessibility.md).
- [ ] **M** Анимации *(опц.)* — Motion, `AnimatePresence`, `<ViewTransition>` — [react.animations](../4.react/react.animations.md).

### 4. Состояние и данные

- [ ] **J** Props drilling → `useContext` (Context API).
- [ ] **J** State management — **Zustand** (самый лёгкий и популярный), **Redux Toolkit** (второй по популярности, крупные проекты); Jotai, MobX, Effector *(опц.)* — [react.zustand](../4.react/react.zustand.md), [react.redux-toolkit](../4.react/react.redux-toolkit.md).
- [ ] **J** Работа с API — `fetch` / axios, загрузка, ошибки, отмена запросов, `use()` + `Suspense` — [react.data-fetching](../4.react/react.data-fetching.md).
- [ ] **J** Server state — **TanStack Query** (кэш, повторные запросы, инвалидация); RTK Query — в Redux-проекте; SWR *(опц.)*; GraphQL-клиенты (Apollo, urql) *(опц.)* — [react.tanstack-query](../4.react/react.tanstack-query.md), [react.rtk-query](../4.react/react.rtk-query.md), [react.graphql](../4.react/react.graphql.md).
- [ ] **M** Продвинутые формы — React Hook Form + Zod; Formik *(устаревает)* — [react.forms-rhf](../4.react/react.forms-rhf.md).

### 5. Производительность

- [ ] **M** Ререндеры — когда и почему компонент перерисовывается, Profiler, методика замера; `<StrictMode>` — [react.performance](../4.react/react.performance.md).
- [ ] **M** Мемоизация — `React.memo`, `useMemo`, `useCallback`; **React Compiler** мемоизирует автоматически — ручная мемоизация нужна реже — [react.memoization](../4.react/react.memoization.md).
- [ ] **M** Lazy components — `React.lazy` + `Suspense`, code splitting; виртуализация длинных списков — react-window, TanStack Virtual — [react.code-splitting](../4.react/react.code-splitting.md).
- [ ] **M** Concurrent — `useTransition`, `useDeferredValue`, `<Activity>` — [react.concurrent](../4.react/react.concurrent.md); хуки для библиотек — `useSyncExternalStore`, `useId` — [react.library-hooks](../4.react/react.library-hooks.md).
- [ ] **M** Error Boundary, Portal, доступная модалка — [react.error-boundaries](../4.react/react.error-boundaries.md), [react.portals](../4.react/react.portals.md).

### 6. Тестирование

- [ ] **M** Unit / компонентные — Vitest (или Jest) + React Testing Library — [react.testing](../4.react/react.testing.md); моки сети — MSW, хуки, сторы — [react.testing-mocks](../4.react/react.testing-mocks.md).
- [ ] **M** End-to-end — Playwright (рекомендуется), Cypress; WebdriverIO *(опц.)* — [react.testing-e2e](../4.react/react.testing-e2e.md).

### 7. Продвинутые темы и новые API

- [ ] **M** Concurrent-функции — `useTransition`, `startTransition`, `useDeferredValue`.
- [ ] **M** React 18 — `useId`, `useSyncExternalStore`, `useInsertionEffect` (для авторов библиотек).
- [ ] **M** React 19 — Actions, `useActionState`, `useFormStatus`, `useOptimistic`, `use()`, `<Activity />`, `useEffectEvent`.
- [ ] **M** SSR, гидратация, streaming — [react.ssr](../4.react/react.ssr.md); Server Components, Server Functions, фреймворки — [react.server-components](../4.react/react.server-components.md); подробно в [Next.js](roadmap.nextjs.md).
- [ ] **M** Безопасность: XSS, `dangerouslySetInnerHTML`, секреты в бандле — [react.security](../4.react/react.security.md); деплой SPA (Docker + nginx, CI) — [devops.spa-deploy](../8.devops/devops.spa-deploy.md).
- [ ] **M** React + AI: потоковый ответ LLM, кнопка Stop, `useChat` из Vercel AI SDK, модель — только через свой сервер — [react.ai-streaming](../4.react/react.ai-streaming.md).
- [ ] **M** React + AI: инструменты (tool calls), генеративный UI, подтверждение опасных действий человеком — [react.ai-tools](../4.react/react.ai-tools.md).
- [ ] **M** Метаданные React 19: `<title>` / `<meta>` в компоненте, стили с `precedence`, `preload` / `preinit` — [react.metadata](../4.react/react.metadata.md).
- [ ] **M** Интернационализация: react-i18next, plural для ru / uk, язык в URL, ленивые словари — [react.i18n](../4.react/react.i18n.md).
- [ ] **M** Реальное время: WebSocket / SSE через `useSyncExternalStore`, переподключение с backoff, сокет + TanStack Query — [react.realtime](../4.react/react.realtime.md).
- [ ] **M** Мониторинг: Sentry (`reactErrorHandler`, Error Boundary, `beforeSend`), source maps в Sentry, а не в `dist`, web-vitals с реальных пользователей — [react.monitoring](../4.react/react.monitoring.md).
- [ ] **M** Кэш на сервере: `cache()` и `cacheSignal` в Server Components, partial prerendering (`prerender` → `resume`) — [react.server-cache](../4.react/react.server-cache.md).
- [ ] **M** React 19 и DOM: ref на `<Fragment>` (фокус, наблюдатели без обёртки), Web Components — свойства и свои события — [react.dom-interop](../4.react/react.dom-interop.md) *(опц.)*.
- [ ] **M** Конечные автоматы для процессов (оплата, мастер): `useReducer` как автомат, XState 5 — `useMachine`, `guard`, `invoke` — [react.state-machines](../4.react/react.state-machines.md) *(опц.)*.
- [ ] **M** Drag-and-drop: dnd-kit — сортировка (`useSortable`, `arrayMove`), зоны сброса, клавиатура и объявления — [react.drag-and-drop](../4.react/react.drag-and-drop.md) *(опц.)*.
- [ ] **M** Таблицы: TanStack Table v9 — сортировка, фильтры, пагинация на клиенте и на сервере, выбор строк, доступная разметка — [react.tables](../4.react/react.tables.md).
- [ ] **M** tRPC: сквозные типы фронта и бэка без codegen, процедуры с Zod, клиент на TanStack Query, коды ошибок — [react.trpc](../4.react/react.trpc.md).
- [ ] **M** Своя библиотека компонентов: Vite library mode, `peerDependencies`, `exports` и типы, tree-shaking, `npm pack`, changesets — [react.component-library](../4.react/react.component-library.md).
- [ ] **M** Offline и PWA: vite-plugin-pwa (precache, `NetworkFirst`), подсказка обновления, сохранённый кэш TanStack Query, мутации без сети — [react.offline](../4.react/react.offline.md).
- [ ] **M** Практикум-итог: приложение по всей серии с тестами и CI — [react.recipe-app](../4.react/react.recipe-app.md), [react.recipe-app-tests](../4.react/react.recipe-app-tests.md).

### 8. Паттерны (все используются в работе)

- [ ] **M** Container / Presentational (UI / Container), Compound Components, Render Props, HOC, Custom Hooks, Slot pattern, Layout composition, Provider pattern, Controlled / Uncontrolled.
- [ ] **M** Общие паттерны → [Паттерны и архитектура](roadmap.patterns.md).

### 9. Теория (собеседования Middle+)

- [ ] **M** Virtual DOM, reconciliation, React Fiber, фазы render и commit, concurrent rendering — [react.internals](../4.react/react.internals.md); hydration, streaming — [react.ssr](../4.react/react.ssr.md).
- [ ] **M** Вопросы и задачи к собеседованию — [react.core-interview](../4.react/react.core-interview.md).

### 10. Архитектура frontend

- [ ] **S** Data flow, разделение ответственности, cohesion и coupling.
- [ ] **S** Слоистая и модульная архитектура, **Feature-Sliced Design**, Atomic Design, DDD для фронта.
- [ ] **S** Monorepo ([pnpm workspaces](../b.tools/tools.pnpm.md)), microfrontends *(опц.)*.

### 11. Дальше

- [ ] **M** Анимации — Motion (бывший Framer Motion), `<ViewTransition>` (стабилен с React 19.3) *(опц.)*.
- [ ] **M** Мобильная разработка — React Native + Expo *(опц.)*.

### Чекпоинт

- [ ] SPA с роутингом, авторизацией (mock), Zustand, TanStack Query, формами на React Hook Form + Zod и тестами.

## Подводные камни

- `useEffect` для вычисления производных данных — достаточно посчитать во время рендера ([KISS — derived state](../c.patterns/patterns.kiss.md)).
- Мутация состояния (`state.push(...)`) — React не увидит изменение.
- Индекс массива в качестве `key` при изменяемом списке.
- Всё состояние в глобальном store — локальное состояние держать локально, серверное — в TanStack Query.
- Преждевременная мемоизация везде — сначала измерить (React DevTools Profiler).

## Ссылки

- Файлы базы: [react.intro](../4.react/react.intro.md), [react.jsx](../4.react/react.jsx.md), [react.components](../4.react/react.components.md), [react.rendering-lists](../4.react/react.rendering-lists.md), [react.events](../4.react/react.events.md), [react.state](../4.react/react.state.md), [react.state-structure](../4.react/react.state-structure.md), [react.context](../4.react/react.context.md), [react.refs](../4.react/react.refs.md), [react.hooks](../4.react/react.hooks.md), [react.typescript](../4.react/react.typescript.md), [react.legacy](../4.react/react.legacy.md), [react.state-management](../4.react/react.state-management.md), [react.redux-toolkit](../4.react/react.redux-toolkit.md), [react.zustand](../4.react/react.zustand.md), [react.forms](../4.react/react.forms.md), [react.forms-rhf](../4.react/react.forms-rhf.md), [react.effects](../4.react/react.effects.md), [react.performance](../4.react/react.performance.md), [react.testing](../4.react/react.testing.md), [React-паттерны](../c.patterns/patterns.react.md)

- Предыдущий: [TypeScript](roadmap.typescript.md) · Следующий: [Frontend PRO](roadmap.frontend.md) → [Next.js](roadmap.nextjs.md)
- Все темы раздела и файлы: [React: все темы](../4.react/react.0-topics.md)
- roadmap.sh: [React](https://roadmap.sh/react) · IT Booster: [роадмапы](https://itbooster.ru/roadmap)
- [react.dev](https://react.dev/learn)
