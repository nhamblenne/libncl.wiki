# What is a command language?

That's a language designed to drive programs by the way of commands. That has some implications in the syntax of NCL:

* the end of line marks the end of a command.

    * An end of command marker at the end of a line must never be needed.

    * The fact that a command needs a continuation line must be deducible from the command line. Continuation line must not be deduced by their starting token or an off-side rule.

* counting spaces at the start of a line to ensure it is nested correctly is not really an option either.

From that we deduce that structure needing a block of code needs either the block of code to be wrapped in some kind of parenthesis, or have a end of block marker.

