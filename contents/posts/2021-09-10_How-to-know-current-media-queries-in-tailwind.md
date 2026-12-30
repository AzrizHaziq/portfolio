---
title: How to know current media queries in tailwind
description: I have difficulty knowing what is the current media queries in my viewport, so in this post I'm sharing how to overcome it.
tags: tailwind, dx
published: true
---

Working with a lot of media queries can be hard for someone like me. `xs` and `sm`, does look the same to my eyes.

So I could not figure it out what is the current media query that is actually running at the moment.

Below are the code that is render on the bottom of your screen right now, and if you had a lot more of sizes feel free to update it accordingly.
Also noted that why it is wrapped with `<div>` block is that, when developer look at devtool, generally I wanted to reduce noise the html DOM.
And same reason goes to `[data-render-media-queries='']`, which to notify user that this is a DOM for debugging.

```html:RenderMediaQuery.html
<div class="fixed bottom-0 w-screen text-center" data-render-media-queries="">
  <div class="block w-full bg-red-500 sm:hidden">xs</div>
  <div class="hidden w-full w-screen bg-pink-500 sm:block md:hidden">sm</div>
  <div class="hidden w-full w-screen bg-yellow-500 md:block lg:hidden">md</div>
  <div class="hidden w-full w-screen bg-green-500 lg:block xl:hidden">lg</div>
  <div class="hidden w-full w-screen bg-blue-500 xl:block 2xl:hidden">xl</div>
  <div class="hidden w-full w-screen bg-primary-500 2xl:block">2xl</div>
</div>
```

You can also do to other media queries like `dark`, `prefer-reduce-motion`.
Lastly, since this is for debugging purpose, it should not be shipped to production.
And in case if you are using `nextjs` there is `env` variables that can help us

```jsx {2}
export function RenderMediaQueries () {
  return process.env.NODE_ENV === 'development' && (
    <div className='fixed bottom-0 ...'>...</div>
  )
}
```

<div class="mq-demo" data-render-media-queries="">
  <div class="mq-xs">xs</div>
  <div class="mq-sm">sm</div>
  <div class="mq-md">md</div>
  <div class="mq-lg">lg</div>
  <div class="mq-xl">xl</div>
  <div class="mq-2xl">2xl</div>
</div>
<style>
  .mq-demo { position: fixed; inset: auto 0 0 0; z-index: 30; text-align: center; color: #0a0a0a; font-weight: 700; }
  .mq-demo > div { display: none; }
  .mq-xs { background: #ef4444; }
  .mq-sm { background: #ec4899; }
  .mq-md { background: #eab308; }
  .mq-lg { background: #22c55e; }
  .mq-xl { background: #3b82f6; }
  .mq-2xl { background: #6366f1; }
  @media (max-width: 639px) { .mq-demo > .mq-xs { display: block; } }
  @media (min-width: 640px) and (max-width: 767px) { .mq-demo > .mq-sm { display: block; } }
  @media (min-width: 768px) and (max-width: 1023px) { .mq-demo > .mq-md { display: block; } }
  @media (min-width: 1024px) and (max-width: 1279px) { .mq-demo > .mq-lg { display: block; } }
  @media (min-width: 1280px) and (max-width: 1535px) { .mq-demo > .mq-xl { display: block; } }
  @media (min-width: 1536px) { .mq-demo > .mq-2xl { display: block; } }
</style>
