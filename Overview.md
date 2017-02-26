> This is overview. Go [[here|User Guide]] for the full user guide.

Artifact is a tool for helping you track your "artifacts" and link them to your
source code (making your source code self documenting). "Artifacts" are simply
pieces of documentation that can be linked together.

Start with an empty directory and run `art init.

Now purt a requirement artifact in `design/purpose.toml`:

```
[REQ-purpose]
text = '''
We need to be able to say hello to both the world and aliens
'''
```

This defines the high level purpose of our "hello world" application.
We can then break this requirement down:

```
[REQ-world]
partof = "REQ-purpose"
text = '''
there **shall** be way to say hello to the world. All of it.
'''

[REQ-aliens]
partof = "REQ-purpose"
text = '''
there **shall also** be a way to say hello to aliens, but
that will be harder
'''
```

We used the `partof` attribute to link these to REQ-purpose. `REQ-purpose` now
has "parts"  `REQ-world` and `REQ-aliens`.

Now we will create a specification for `REQ-world`:

```
[SPC-world]
text = '''
The hello-world function shall say hello by printing it on
the cmdline
'''
```

Here we did not have to use `partof` because these are linked automatically
(they are of different types with the same name). We can also define a test:

```
[TST-world]
text = '''
To make this testable, there will be an intermediary
function that can test it before printing.
'''
```

Okay, we have designed the "world" part of our application. Now we might write
some source code. We create a `src/` directory and add it to
`.art/settings.toml`
```
artifact_paths = [
    "{repo}/design"
]
code_paths = [
    "{repo}/src",
]
```

We now create create our source code at `src/hello.py` and write:
```
def hello_world():
    """Say hello to the world
    partof: #SPC-world
    """
    print "hello world!"
```

Now run: `art ls`

![art ls](data/example-hello.png)

This lists our artifact's so far We can see that `SPC-world` is 100% done but
not tested.

Now run: `art export html`

This exports our artifacts as html. Open `index.html` in the browser of your
choice. It should look like this: https://vitiral.github.io/artifact-example/

That's the entire overview. For a larger tutorial see the [[In Depth Guide]]
