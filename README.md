<h1 align="center">
  use-react-intl-formatters
</h1>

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

<h3>📦 Packages</h3>

This repository is a monorepo using workspaces.

| Package                                                         | Version                                                                                                                                                    | Description                                     |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| [use-formatted-message](packages/use-formatted-message)         | <a href="https://npmjs.org/package/use-formatted-message"><img src="https://img.shields.io/npm/v/use-formatted-message.svg?style=flat-square"></a>         | react-intl formatted message hook with use memo |
| [use-react-intl-formatters](packages/use-react-intl-formatters) | <a href="https://npmjs.org/package/use-react-intl-formatters"><img src="https://img.shields.io/npm/v/use-react-intl-formatters.svg?style=flat-square"></a> | react-intl format hooks with use memo           |
