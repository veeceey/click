(glossary)=

# Glossary

This glossary defines terms as they are used throughout the Click
documentation. Refer to this page when a term's meaning is unclear or
seems ambiguous.

```{glossary}

Argument
    A {ref}`parameter <parameters>` that is passed to a command by
    position on the command line, rather than by a name prefixed with
    dashes. In Click, arguments are created with the {func}`@click.argument() <click.argument>`
    decorator. Unlike {term}`options <Option>`, arguments are positional,
    cannot act as flags, and are not fully documented in the automatic
    help page.

Callback
    A Python function that is invoked when a {term}`command <Command>` or
    {term}`parameter <Parameter>` is processed. Command callbacks receive
    the resolved parameter values as keyword arguments. Parameter
    callbacks can transform or validate individual values.

Command
    The basic unit of a Click application. A command wraps a Python
    function so that it can be invoked from the {term}`terminal`.
    Commands are created with the {func}`@click.command() <click.command>`
    decorator. See {class}`click.Command`.

Command Line Application
    A program designed to be run from a {term}`terminal` rather than
    through a graphical interface. Click is a toolkit for building
    command line applications in Python.

Command Line Utility
    A small, focused {term}`command line application` that performs a
    specific task, such as file conversion, text processing, or system
    administration.

Context
    An object ({class}`click.Context`) that holds the state for an
    entire command invocation. Each command gets its own context, and
    contexts form a linked chain when {term}`groups <Group>` invoke
    subcommands. The context carries the parsed parameters, the
    associated command, and any user-defined object (accessible via
    ``ctx.obj``).

Decorator
    A Python language feature used extensively by Click to attach
    behavior to functions. Click provides decorators such as
    {func}`@click.command() <click.command>`,
    {func}`@click.option() <click.option>`, and
    {func}`@click.argument() <click.argument>` that turn ordinary
    functions into CLI components.

Eagerness
    A property of a {term}`parameter <Parameter>` that causes it to be
    processed before non-eager parameters. Eager parameters are typically
    used for options like ``--help`` and ``--version`` that print
    information and exit immediately.

Flag
    A boolean {term}`option <Option>` that does not accept a value. It
    is either present or absent on the command line (e.g. ``--verbose``
    or ``--debug/--no-debug``). In Click, flags are created by setting
    ``is_flag=True`` on an option or by using a ``/`` separator in the
    option declaration.

Group
    A {term}`command <Command>` that acts as a container for
    subcommands, allowing you to build multi-level CLI applications.
    Groups are created with the {func}`@click.group() <click.group>`
    decorator. See {class}`click.Group`.

Option
    A named {term}`parameter <Parameter>` identified on the command line
    by a prefix such as ``-v`` or ``--verbose``. In Click, options are
    created with the {func}`@click.option() <click.option>` decorator.
    Options can have defaults, help text, prompts, environment variable
    support, and may act as {term}`flags <Flag>`.

Parameter
    A general term for any input that a {term}`command <Command>`
    accepts. In Click there are two kinds of parameters:
    {term}`options <Option>` and {term}`arguments <Argument>`.

Parameter Type
    An object that defines how a raw string value from the command line
    is converted and validated. Click includes built-in types such as
    ``STRING``, ``INT``, ``FLOAT``, ``BOOL``, ``Path``, ``Choice``, and
    ``DateTime``. Custom types can be created by subclassing
    {class}`click.ParamType`.

Terminal
    An interface (also called a console, shell, or command prompt) used
    to interact with a computer by typing text commands. Click
    applications are designed to run in a terminal.
```
