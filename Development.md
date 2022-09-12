In addition to doing the setup in [Getting Started], a few extra steps are needed in order to start working on ReadToMyShoe as a developer.

## Compiler flags

If you want to work on this repo in an IDE, it will be easiest if you put the following lines in your `~/.cargo/config` file. This is necessary because `web_sys` gates unstable features via cfg. I know, this is very weird.
```
[build]
rustflags = ["--cfg=web_sys_unstable_apis"]
rustdocflags = ["--cfg=web_sys_unstable_apis"]
```

If you already have `rustflags` and `rustdocflags` set, just add the `--cfg` flags to the end of the list.

## Dependencies

To run in dev mode, you must install `cargo-watch`. This is a filesystem watcher that tells the server to autoreload whenever a file is changed:
```
cargo install cargo-watch
```

## Running in development mode

Running `scripts/dev.sh` will run the server in "development mode". The server will restart every time you make a change to the source code. When you run the script, it will start a server on `localhost:9382`.

**NOTE 1:** Currently, running in dev mode will cause most of the assets to fail to load. This means images will be broken, as well as PWA manifests, and service worker scripts. This is an [open issue](https://github.com/rozbb/readtomyshoe/issues/21).

**NOTE 2:** If you run ReadToMyShoe on your local network or generally without HTTPS, most web browsers will NOT cache anything. This is because Service Workers are only allowed in "secure contexts" (meaning via HTTPS or on localhost).

## Playing with text extraction

[`trafilatura`](https://github.com/adbar/trafilatura/) is a fantastic article extraction utility. To play around with it, go to the `python_deps/` folder and run
```
PYTHONPATH=. ./bin/trafilatura
```