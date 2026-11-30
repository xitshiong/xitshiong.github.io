# Third-party code

## Simple Icons — Gmail

The Gmail SVG in `src/Pages.tsx` comes from [Simple Icons](https://github.com/simple-icons/simple-icons/blob/develop/icons/gmail.svg), distributed under [CC0 1.0](https://github.com/simple-icons/simple-icons/blob/develop/LICENSE.md). The Instagram and LinkedIn icons use the existing Lucide dependency. Brand marks identify the owner's contact destinations; they do not imply affiliation.

## Skiper UI — Skiper 40 Animated Link

`src/SkiperLink.tsx` and the `.skiper-*` CSS adapt Link001, Link004 and Link005
from the official `@skiper-ui/skiper40` shadcn registry source, retrieved using
`npx shadcn view @skiper-ui/skiper40`.

Author: gxuri / @gurvinder-singh02
Website: https://gxuri.me
Twitter: https://x.com/gxuri__
Skiper UI: https://skiper-ui.com/

The source's License & Usage notice:
- Free to use and modify in both personal and commercial projects.
- Attribution to Skiper UI is required when using the free version.
- No attribution required with Skiper UI Pro.

Attribution is retained here, in the component header, and in the README. The original
source describes these interactions as inspired by https://cursor.com/?from=home,
independent recreations that do not claim ownership or association with Cursor.

This adaptation replaces Next Link and Tailwind utilities with React Router,
native anchors and the existing portfolio CSS. It adds keyboard-focus feedback,
visible touch arrows, secure external-link attributes, and reduced-motion support.

## Uiverse — buttons and hinged card previews

The light-sweep and arrow-feedback treatment on `.button` is adapted from
[Button by satyamchaudharydev](https://uiverse.io/satyamchaudharydev/rude-wolverine-24).
The bottom-hinged description panel on `.archive-reveal` is adapted from
[Card by gharsh11032000](https://uiverse.io/gharsh11032000/selfish-owl-57).

The adaptations use this portfolio's typography and palette, keep hit targets
stationary, support keyboard focus, avoid infinite hover loops, and respect
reduced-motion preferences. The navigation and opening typography use the
project's existing Motion library; no Uiverse scripts or runtime are loaded.

MIT License

Copyright - 2026 satyamchaudharydev (satyam)

Copyright - 2026 gharsh11032000 (Harsh Gupta)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Magic UI — ScrollProgress

The previously used `src/ScrollProgress.tsx` adapted the scroll progress component from
https://github.com/magicuidesign/magicui/blob/main/apps/www/registry/magicui/scroll-progress.tsx
to use the device's scroll container and the portfolio's CSS tokens.

MIT License

Copyright (c) Magic UI

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
