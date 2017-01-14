These are instructions for how to develop for rst. This is tested for linux only,
but should work for any OS (all tools are cross-platform)

- First, install rust and cargo with [rustup](https://github.com/rust-lang-nursery/rustup.rs)
- for the web-ui:
    - install [node.js](https://nodejs.org/en/) by downloading or
        via your package manager
    - install elm and webpack globally with `npm install -g elm webpack`
- clone the source code and navigate to it
    - `git clone https://github.com/vitiral/rst.git; cd rst`
- compile the code:
    - `cargo build --release --features web`

If that works, there are a few additional tools
- you need [git](https://git-scm.com/) for version control
- [justfile](https://crates.io/crates/just) is how to access developer build commands
    - `cargo install just` to install it
    - call `just -l` from the project root to list all commands
    - view the [justfile](https://github.com/vitiral/rst/blob/master/justfile)
        itself to see what is going on and browse how to use the commands
