# Install

Packages for [Rune releases](https://github.com/rune-prog-lang/glados/releases) are available on GitHub.
This page gives an overview of available installation methods.

---

## Linux - Install from release

Install via `curl`:

```console
$ curl -L https://github.com/rune-prog-lang/glados/releases/download/v0.11.0/rune-linux -o rune && chmod +x rune
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed
  0      0   0      0   0      0      0      0                              0
100  7.62M 100  7.62M   0      0 12.12M      0                              0
```

## Linux - Build from source

The Rune compiler is not yet self-hosted. It is built in `Haskell`. In order to build from source, you will need the following packages:
- **Makefile:** the project builder
- **Stack:** to build dependencies and haskell compiler

