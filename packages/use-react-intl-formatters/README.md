<h1 align="center">
  use-react-intl-formatters
</h1>

<p align="center">
  react-intl format hooks with use memo
</p>

<p align="center">
  <a href="https://npmjs.org/package/use-react-intl-formatters"><img src="https://img.shields.io/npm/v/use-react-intl-formatters.svg?style=flat-square" alt="npm version"></a>
  <a href="https://npmjs.org/package/use-react-intl-formatters"><img src="https://img.shields.io/npm/dw/use-react-intl-formatters.svg?style=flat-square" alt="npm downloads"></a>
  <a href="https://npmjs.org/package/use-react-intl-formatters"><img src="https://img.shields.io/node/v/use-react-intl-formatters.svg?style=flat-square" alt="node version"></a>
  <a href="https://npmjs.org/package/use-react-intl-formatters"><img src="https://img.shields.io/npm/types/use-react-intl-formatters.svg?style=flat-square" alt="types"></a>
</p>

> [!WARNING]
> **Deprecated.** react-intl 12 types the values of `formatMessage` from the message descriptor, which these hooks would hide behind their own looser signatures, and react-intl already caches its formatters. Use `useIntl()` from react-intl directly:
>
> ```ts
> const intl = useIntl();
> intl.formatMessage(descriptor, values); // was useFormattedMessage(descriptor, values)
> intl.formatDate(value, { format, timeZone }); // was useFormattedDate(value, { format, timeZone })
> intl.formatTime(value, { format, timeZone }); // was useFormattedTime(value, { format, timeZone })
> ```
>
> Wrap a call in `useMemo` only where a render depends on a stable result.

## Install

```bash
npm install --save use-react-intl-formatters
```

## Usage

```js
import useReactIntlFormatters from "use-react-intl-formatters";

console.log(useReactIntlFormatters);
```
