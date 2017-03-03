These are instructions for how to develop for artifact. This is tested for linux
only, but should work for any OS (all tools are cross-platform)

- install the released artifact by following the [[User Guide]]
- First, install rust and cargo with [rustup][1]
	- install nightly rust: `rustup install nightly`
- for the web-ui:
    - install [node.js][2] for your OS
    - install elm and webpack globally with `npm install -g elm webpack`
- clone the source code and navigate to it
    - `git clone https://github.com/vitiral/artifact.git; cd artifact`
- compile the code:
    - `cargo build --release --features server`
- run all the commands in the `update` command at the end of the
    [justfile][3] (or run `just update` if you have just installed)


[1]: https://github.com/rust-lang-nursery/rustup.rs
[2]: https://nodejs.org/en/
[3]: https://github.com/vitiral/artifact/blob/master/justfile
When that works, there are a few additional tools
- you need [git](https://git-scm.com/) for version control
- [justfile](https://crates.io/crates/just) is how to access developer build commands
    - just does **not support Windows (yet)**
    - `cargo install just` to install it
    - call `just -l` from the project root to list all commands
    - view the [justfile](https://github.com/vitiral/artifact/blob/master/justfile)
        itself to see what is going on and browse how to use the commands
