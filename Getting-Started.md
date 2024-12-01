## Adding Delta to Your Project

To add the Delta library to your Rust project, you need to include it in your `Cargo.toml` file. Follow these steps:

1. Open your project's `Cargo.toml` file.
2. Add the following line under `[dependencies]`:

```toml
[dependencies]
deltaml = { git = "https://github.com/delta-rs/delta", branch = "master" }
```

Currently we have not published Delta to [crates.io](https://crates.io), but if you want to experiment with it you can include it above as a git dependency.