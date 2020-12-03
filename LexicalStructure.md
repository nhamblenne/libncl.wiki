# NCL Lexical Structure

## Character set

The only character set for NCL is Unicode, and more precisely in its UTF-8 encoding. Non-ASCII characters are not admitted outside of strings and comments.

## White spaces

    white ::= HT VT FF ' '

Whites are skipped

## End of lines

    eol ::= CR
        ::= CR LF
        ::= LF
        ::= LF CR

End of lines are skipped or are an equivalent to `';'` depending on the places where they occur.

## Comments

    comments ::= '#' [^CR LF]*

Comments start with a sequence of `#` followed by a space and ends at the end of line. The initial `#` must start a line or be preceded by a white space or an eol.

    comments ::= '(' '#' ([^CR LF '#'] | '#' [^CR LF ')' ])* '#' ')'

A second kind of comments, starts with `(#` and ends with `#)`. It's an error if that comment contains an eol.

Any characters are admitted in comments, even control characters.

## Identifiers

