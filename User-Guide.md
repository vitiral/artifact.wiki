## Contents

- **[[Overview]]**: a quick and dirty overview of the features. Also see
  "Summary" below
- **[[In Depth Guide]]**: can also run `art tutorial`.
- **[[Best Practices]]**
- **[Simple Quality][1]**: free online book which uses this tool to teach
  quality best practices
- **[[Exporting Html]]**: see how to export your design docs into a searchable
    static webpage that can be hosted through github
- **[Project Homepage][2]**
- **[Issue Tracker][3]**
- [![Chatroom](https://badges.gitter.im/artifact-app/Lobby.svg)][4]
    for quick questions or for contributors to chat.
- reach the author at vitiral@gmail.com or
    [@vitiral](https://twitter.com/vitiral)

[1]: https://vitiral.gitbooks.io/simple-quality/content/
[2]: (http://www.github.com/vitiral/artifact).
[3]: https://github.com/vitiral/artifact/issues

## Summary

Artifact is a design doc tool made for developers. It allows anyone to
easily write and link their design docs both to each other and to source code,
making it easy to track how complete their project is.
Documents are revision controllable, can be rendered as a static
web page and have a full suite of command line tools for searching,
formatting and displaying them.

Here is an ultra rough overview of the tool (for a more descriptive overview see
[[Overview]]):
- An example repository is here: https://github.com/vitiral/artifact-example
- initialize your repo with `art init`
- write artifact's in text files in `design/`
    - four kinds: `REQ`, `RSK`, `SPC`, `TST`
    - name them like: `[ART-name]`
    - link them like: `partof = "ART-name"`
    - `SPC-name` is automatically partof `REQ-name` (if "name" is the same)
        - note: also true for `TST->SPC`, not true for `RSK` types
    - `SPC-name-foo` is automatically partof `SPC-name` (same prefix)
- Add your source code path (and other settings) in `.art/settings.toml`
- link artifacts to their implementation in any kind of utf-8 file: `#ART-name`
- list them with `art ls`
- export a [static webpage][10] with `art export html`
- check for errors with `art check`
- format with `art fmt`
- get help with `art [subcommand] -h`

That is 90% of the tool. The tutorials mostly exist to help new developers learn
about quality best practices and how to write requirements in general. More
seasoned developers can probably just check out the [[Best Practices]] page and
skim the [Simple Quality][1] book before writing their design docs.

[10]: https://vitiral.github.io/artifact-example/
