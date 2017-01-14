Welcome to the user's guide to using rst! rst is a requirements tracking
tool made for developers, to learn more about it's overall purpose,
check out the [project homepage](http://www.github.com/vitiral/rst).

This guide is a basic overview of rst, for a more in-depth guide check out
the [[In Depth Guide|In Depth Guide]], which can also be run interactively
via the command line.

# Installation

rst is compiled for linux, mac and windows. You can find releases on the
**[github release page](https://github.com/vitiral/rst/releases)**.

For Linux and Mac, simply download and unpack the tarball with
`tar -zxvf RELEASE.tar.gz`. Then put it somewhere in your
[PATH](http://unix.stackexchange.com/questions/26047/how-to-correctly-add-a-path-to-path)

For Windows, simply download the zip, unzip it and run `./rst.exe` via git-bash
or some other linux emulator. It seems that the \*windows-gnu.zip works the best
for windows10.

## Installing with [cargo](https://github.com/rust-lang/cargo)

> Note: this method will include a json-rpc server but not the web-ui frontend.
> For instructions on how to install the whole package from source, see the
> [[Developer build system|Developer build system]].

You can also install rst with cargo
- First, install rust and cargo with [rustup](https://github.com/rust-lang-nursery/rustup.rs)
- If you want the web-ui, also install [node.js](https://nodejs.org/en/) by downloading or
    via your package manager
- If you want the web-ui, run `npm install -g elm webpack`
- clone the source code and cd: `git clone https://github.com/vitiral/rst.git; cd rst`
- compile the code: `cargo build --release --features web`

> Note: you can leave of "--features web" if you only want the command line ui

> Note: on windows, you will have to manually compile the javascript code.
> Simply `cd web-ui; npm run build` and it will be compiled.

