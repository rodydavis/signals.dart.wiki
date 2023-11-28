Signals.dart is a complete dart port of [Preact signals](https://preactjs.com/blog/introducing-signals/) and takes full advantage of [signal boosting](https://preactjs.com/blog/signal-boosting/).

In addition to the core methods (`signal`, `computed`, `batch`, `untracked`, `effect`) ported, there are signals for `Future`, `Stream`, `Map`, `Set`, `List`, and `Iterable`.

When used in Flutter there is a `watch` extension that can rebuild the nearest widget on value changes.

[DartPad example](https://dartpad.dev/?id=d5f16f6be22e716d90419e41d10f281a)