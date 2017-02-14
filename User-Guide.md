Welcome to the user's guide for artifact! artifact is a requirements tracking
tool made for developers, to learn more about it's overall purpose,
check out the [project homepage](http://www.github.com/vitiral/artifact).

This guide is a basic overview of artifact, for a more in-depth guide check out
the [[In Depth Guide]], which can also be run interactively
at the cmdline via `art tutorial`.

# Installation

artifact is compiled for linux, mac and windows. You can find releases on the
**[github release page](https://github.com/vitiral/artifact/releases)**.

For Linux and Mac, simply download and unpack the tarball with
`tar -zxvf RELEASE.tar.gz`. Then put it somewhere in your
[PATH](http://unix.stackexchange.com/questions/26047/how-to-correctly-add-a-path-to-path)

For Windows, simply download the zip, unzip it and run `./artifact.exe` via git-bash
or some other linux emulator. It seems that the \*windows-gnu.zip works the best
for windows10.

## Installing with [cargo](https://github.com/rust-lang/cargo)

> Note: this method will include a json-rpc server but not the web-ui frontend.
> For instructions on how to install the whole package from source, see the
> [[Developer build system|Developer build system]].

You can also install artifact with cargo
- First, install rust and cargo with [rustup](https://github.com/rust-lang-nursery/rustup.rs)
- If you want the web-ui, also install [node.js](https://nodejs.org/en/) by downloading or
    via your package manager
- If you want the web-ui, run `npm install -g elm webpack`
- clone the source code and cd: `git clone https://github.com/vitiral/artifact.git; cd artifact`
- compile the code: `cargo build --release --features web`

> Note: you can leave of "--features web" if you only want the command line ui

> Note: on windows, you will have to manually compile the javascript code.
> Simply `cd web-ui; npm run build` and it will be compiled.


# Ultra Simple Tutorial
> **For a full tutorial, go to [[In Depth Guide]] and/or install artifact and run `art tutorial`**

In this tutorial we will write an ultra simple "hello world" program while tracking
the requirements for it. The example language is python, but artifact can track any language.

The process for doing this would be as follows:
 - `mkdir example; cd example`: make an empty folder
 - `art init`: initialize the project for tracking requirements
 - edit `reqs/design.toml` in your favorite editor to write your requirements and design.
    This might look like:
```
# reqs/design.toml
[REQ-purpose]
text = '''
we need to be able to say hello to both the world and aliens
'''

[REQ-world]
partof = "REQ-purpose"
text = '''
there **shall** be way to say hello to the world. All of it.
'''

[SPC-world]
text = '''
The hello-world function shall say hello by printing it on
the cmdline
'''

[TST-world]
text = '''
To make this testable, there will be an intermediary
function that can test it before printing.
'''

[REQ-aliens]
partof = "REQ-purpose"
text = '''
there **shall also** be a way to say hello to aliens, but
that will be harder
'''

[SPC-aliens]
text = '''
I think we should use SETI or something
'''
```
- now run `art ls` to see everything you've written formatted nicely in a table
    (it's all red because none of it is implemented yet!)

Let's pause here for a second and talk about what has happened. We have:
- wrote our high level purpose (REQ-purpose)
- wrote a sub-requirement (REQ-world) and linked it to REQ-purpose using
    "partof". Look in the output of `art ls` for the `parts` field and
    notice that the links exist.
- wrote a specification for that requirement (SPC-world) which is linked
    automatically to REQ-world because it has the same name.
- wrote a test design for that specification (TST-world) which is also
    linked automatically.
- wrote some other requirements/specs for aliens, which we want to implement
    in the future

Okay, now that we've written our requirements and design, let's implement them
and see how good artifact is at tracking!
 - `mkdir src`
 - edit `src/hello.py` in your favorite editor
```
#!/usr/bin/python2

def _hello_world():
    ''' an intermediary function to allow for testing '''
    return "hello world!"

def test_greeting():
    '''
    test that the greeting works as expected
    partof: #TST-world
    '''
    assert _hello_world() == "hello world!"

def hello_world():
    '''
    say hello to the world
    partof: #SPC-world
    '''
    print _hello_world()

if __name__ == '__main__':
    test_greeting()
    hello_world()
```
 - `python2 src/hello.py`: it says hello world! That is good design :)
 - edit `.art/settings.toml` and add `"{repo}/src"` to `code_paths`
 - `art ls` to show what you have accomplished -- many things are now
    green, good job!

![artifact ls example](http://i.imgur.com/GrDFLxr.png?1)

 - `art check` to validate that there are no errors
 - `art server` to host the requirements on a server and view it a browser

As you can see, we've finished our specs and tests for saying hello to the world,
but not to the aliens. If the aliens arrived, it would be nice to know whether you
can say hello -- **artifact** can help you do that!
