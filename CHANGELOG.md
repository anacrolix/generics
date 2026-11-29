# Changelog

All notable changes to [anacrolix/generics](https://github.com/anacrolix/generics) are documented in this file.

## [v0.3.0] - 2026-11-30

`Option` methods that change the value's type, using Go 1.27 generic methods.

**Breaking changes:** with Go 1.27 or later, `Option.AndThen` is a generic method
`func[U any](func(V) Option[U]) Option[U]`. Calls that pass a `func(V) Option[V]` still compile,
but method values or interfaces relying on the old signature don't. Older toolchains keep the old
(deprecated) method.

Changes:

- Add `Option.Map`, and let `Option.AndThen` return an `Option` of a different type, with Go 1.27
  or later. `option.Map` is deprecated in favour of the method (#2, `05a545e`)
- go.mod now says `go 1.21`; CI added (#1, #2)
