<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-pairs">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# js-pairs

[![CI](https://github.com/hexlet-components/js-pairs/actions/workflows/nodeci.yml/badge.svg)](https://github.com/hexlet-components/js-pairs/actions/workflows/nodeci.yml)
[![Check](https://github.com/hexlet-components/js-pairs/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/js-pairs/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-pairs), образовательного проекта.

## Зачем это нужно

Пара это простейшая структура из двух значений. Библиотека нужна курсам, где пары строятся **на замыканиях**, а не на объектах языка: `cons` возвращает функцию, которая помнит два значения, а `car` и `cdr` её спрашивают.

Смысл упражнения в том, что структура данных получается из одних функций. Никакого «контейнера» внутри нет, хранение обеспечивает область видимости.

## Install

```sh
npm install @hexlet/pairs
```

## Usage example

```javascript
import {
  cons, car, cdr, toString, isPair,
} from '@hexlet/pairs';

const pair = cons(3, 5);

isPair(pair); // true

car(pair); // 3
cdr(pair); // 5

toString(pair); // (3, 5)
```

### TypeScript

Full type definitions ship with the package:

```ts
import { cons, car } from '@hexlet/pairs'
import type { Pair } from '@hexlet/pairs'

const pair: Pair<number, string> = cons(1, 'hexlet')
const left = car(pair) // type: number
```

For more information, see the [Full Documentation](https://github.com/hexlet-components/js-pairs/tree/master/docs)

## Development

- `npm test` &mdash; run Vitest
- `npm run lint` &mdash; ESLint (JS + TS)
- `npm run typecheck` &mdash; strict TypeScript diagnostics
- `npm run build` &mdash; emit ESM artifacts to `dist/`
