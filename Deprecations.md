# Deprecations

This page will document features we remove or change that are no longer backwards compatible as well as give you workarounds and best practices

## Aura Bars

In 2.14 we deprecated the `Sticky Duration` option. If you were using it in combination with custom code that used `SetDurationInfo`, setting `Maximum Progress` to the value should achieve the same result.