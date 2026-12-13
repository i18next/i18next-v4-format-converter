# Introduction

[![Actions](https://github.com/i18next/i18next-v4-format-converter/workflows/node/badge.svg)](https://github.com/i18next/i18next-v4-format-converter/actions?query=workflow%3Anode)
[![Actions deno](https://github.com/i18next/i18next-v4-format-converter/workflows/deno/badge.svg)](https://github.com/i18next/i18next-v4-format-converter/actions?query=workflow%3Adeno)
[![npm version](https://img.shields.io/npm/v/i18next-v4-format-converter.svg?style=flat-square)](https://www.npmjs.com/package/i18next-v4-format-converter)

This package helps to convert old i18next translation resources to the new i18next v4 json format. *(It will only handle keys with the default pluralSeparator `_`)*

## Online version

There's also a web version you can directly use [here](https://i18next.github.io/i18next-v4-format-converter-web/).

# Getting started

Source can be loaded via [npm](https://www.npmjs.com/package/i18next-v4-format-converter).

```bash
# npm package
$ npm install i18next-v4-format-converter
```

Usage via code:

```js
import { transformNamespace } from 'i18next-v4-format-converter'
const transformed = transformNamespace('en', {
  someKey: 'normal',
  different: 'normal two',
  myKey: 'singular key',
  myKey_plural: 'plural key'
})
// {
//   someKey: 'normal',
//   different: 'normal two',
//   myKey_one: 'singular key',
//   myKey_other: 'plural key'
// }
```

for Deno:

```js
import { transformNamespace } from 'https://deno.land/x/i18next_v4_format_converter/index.js'
const transformed = transformNamespace('ar', {
  someKey: 'normal',
  different: 'normal two',
  myKey_0: 'no keys',
  myKey_1: 'one key',
  myKey_2: 'two keys',
  myKey_3: 'few {{count}} keys',
  myKey_4: 'many {{count}} keys',
  myKey_5: 'other {{count}} keys'
})
// {
//   someKey: 'normal',
//   different: 'normal two',
//   myKey_zero: 'no keys',
//   myKey_one: 'one key',
//   myKey_two: 'two keys',
//   myKey_few: 'few {{count}} keys',
//   myKey_many: 'many {{count}} keys',
//   myKey_other: 'other {{count}} keys'
// }
```

Usage via CLI:

```sh
# use it with npx
npx i18next-v4-format-converter -i /Users/user/my/input -o /Users/user/my/output

# or install it globally
npm install i18next-v4-format-converter -g

# -i is the input path
# -o is the output path
# if the output path is not provided the, it will save the result in the input path (replaces existing files)

i18next-v4-format-converter -i /Users/user/my/input -o /Users/user/my/output
# i18next-v4-format-converter /Users/user/my/input -o /Users/user/my/output
# i18next-v4-format-converter -o /Users/user/my/output
# i18next-v4-format-converter -i /Users/user/my/input
# i18next-v4-format-converter
```

*Make sure your folder structure looks like this:*

```sh
└── language
   └── namespace.json
```

i.e.
```sh
├── en
│  ├── translation.json
│  └── common.json
└── de
   ├── translation.json
   └── common.json
```

## Locize, from the people who maintain i18next

[Locize](https://www.locize.com/i18next) is our translation management service, and its customers fund the work on i18next. It fits when people who do not write code change the texts, and when every language should be updated in one place.
