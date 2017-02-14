These are instructions for how to develop for artifact. This is tested for linux only,
but should work for any OS (all tools are cross-platform)

- install the released artifact by following the [[User Guide]]
- First, install rust and cargo with [rustup](https://github.com/rust-lang-nursery/rustup.rs)
	- install nightly rust: `rustup install nightly`
- for the web-ui:
    - install [node.js](https://nodejs.org/en/) for your OS
    - install elm and webpack globally with `npm install -g elm webpack`
- clone the source code and navigate to it
    - `git clone https://github.com/vitiral/artifact.git; cd artifact`
- compile the code:
    - `cargo build --release --features web`

When that works, there are a few additional tools
- you need [git](https://git-scm.com/) for version control
- [justfile](https://crates.io/crates/just) is how to access developer build commands
    - `cargo install just` to install it
    - call `just -l` from the project root to list all commands
    - view the [justfile](https://github.com/vitiral/artifact/blob/master/justfile)
        itself to see what is going on and browse how to use the commands
