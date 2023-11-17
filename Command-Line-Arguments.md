**This page is out of date. For a brief description of all command line arguments to the `./dpt` and `./dptc` binaries, run `./dpt --help` or `./dptc --help`. **

This page serves to document the command-line arguments Lucid takes. 

## Printing
These arguments control what and how much information Lucid prints during execution.

- "--verbose": If this flag is set, Lucid will print out the entire program after preprocessing step.
- "--verbose_types": If this flag is set, Lucid will print out much more complicated type annotations, which more closely match how the types are stored internally.
- "--show_effects": If this flag is set, Lucid will print out information about "effects", which are used internally by the type system to track the global ordering.
- "--tvars": If this flag is set, Lucid will be even more explicit when printing types contained in TVar Links. Don't bother using it unless you know what you're doing.
- "-m": Maximum printing. Sets all of the above flags at once.

## Other

- "--spec [filepath]": Contains the path to the specification file Lucid should use during interpretation. If none is provided, Lucid will automatically search for a file with the same name as the program file, but with the extension ".json" instead of ".dpt". If none is found, Lucid will skip the interpretation step.

