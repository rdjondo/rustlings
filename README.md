# [Rustlings](https://rustlings.rust-lang.org) 🦀

Small exercises to get you used to reading and writing [Rust](https://www.rust-lang.org) code - _Recommended in parallel to reading [the official Rust book](https://doc.rust-lang.org/book) 📚️_

Visit the **website** for a demo, info about setup and more:

## ➡️ [rustlings.rust-lang.org](https://rustlings.rust-lang.org) ⬅️

## Running with Podman Compose

If you have [Podman](https://podman.io) and [podman-compose](https://github.com/containers/podman-compose) installed, you can run Rustlings from a clone of this repository without installing Rust locally:

```bash
podman-compose up
```

This builds the container image on first run, compiles Rustlings against your local checkout, and starts it in the foreground. Press `Ctrl+C` (or run `podman-compose down` from another terminal) to stop it.
