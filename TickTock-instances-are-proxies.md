### TickTock instances are Proxies
An instance is actually a [`Proxy`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)
for a [`Date`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) instance.

When one creates a TickTock instance, it can be used like a regular JS `Date`.

This means that all native methods and properties for a `Date` can be used with an instance (e.g. `[instance].toLocaleString()`).