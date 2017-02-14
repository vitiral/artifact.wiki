# artifact Best Practices

These are a few of the (alpha) best practices when using artifact.

### too-many-pieces: Do not break into too many pieces
artifact is a great tool for breaking up your design, so much so that it is
tempting to specify every detail as it's own requirement. Don't!

Avoid this:
- SPC-db-table
- SPC-db-table-names
- SPC-db-table-transactions
- SPC-db-table-stores
- etc...

If you can write out your SQL table specification in a single requirement, do that!
Just because you will break things apart in your code doesn't mean you should break
it apart in your design docs. Doing so pollutes your docs when you run `art ls` and is a
nightmare to maintain.


### short-names: Keep artifact names as short as possible
Nobody wants to read `REQ-ui-web-design-frontend-edit-text`. That level of
nesting is simply not necessary. Something like `REQ-ui-edit` or `REQ-web-edit`
will suffice. If it doesn't you probably need to combine and trim down your
requirements.


### useful-numbers: Use simple numbers as the first value
### for special requirements
In general, numbers as artifact names should be avoided. However, for categorizing
they are very useful as they keep the name short and simple.

The following nomenclature is recommended: `ART-X-topic` where
`X` is one of:
**0. definition and process**: This comes before purpose or high
    level specification and is where you define the rules for your
    requirements. For example, `REQ-0-assertions` might specify
    what **shall, will and should** will mean.
**1. purpose requirements**: These detail at the highest possible level
    what the project is for and are always REQuirements
**2. high-level requirements**: These are either requirements,
    specifications, risks or tests and detail the general strategy
    that things will be accomplished. For SPC you can think of these
    as your "high level design"

Typically anything that begins with 0-2 will **not** be implemented
directly in code, but instead have sub-artifacts.

Additional artifacts will **not** have a number in front of them.

### no-numbers: Use only human readable names
Except for the useful-numbers in the previous section, artifact
names should avoid using numbers. If you are tempted to call
something `SPC-foo-1` just break down the different items of
`foo` in a bullet point list in it's `text` field.

Then, if you want to reference it in your source code,
just say something like `see SPC-foo.1`.

Periods (`.`) are actually invalid characters in artifact, and there
is a possibly that the above will actually be seen to mean something
special.

### abbreviations: abbreviate names
artifact is intended to be used as a cmd line tool, so keeping
names short is very nice.

This is mostly useful for larger projects.

It is also good to define all your abbreviations `REQ-0-brev`

### prefix-acronyms: create acronyms for your prefixes
Use an acronym or abbreviation for your prefixes.

One of the main use cases of short names is for the categories
of your artifacts. For instance, say your storage product had the
following features:
- transport
- data availability
- data recovery
- remote replication
It would be annoying to have artifacts like `REQ-transport-drive`
or `REQ-remote_replication-protocol`. Instead, use an acronyms:

- **TP**: transport
- **DA**: data availability
- **DR**: data recovery
- **RR**: remote replication

Now your requirements look like `REQ-TP-drive` and `REQ-RR-protocol`,
which is much shorter and more readable when looking at a large list.

### uniformity: keep names uniform
artifact automatically makes SPC-foo a partof REQ-foo and that is
because they should be related. Make sure your requirement
names have meaning.
