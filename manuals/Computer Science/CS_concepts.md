# Globbing

- [Wikipedia](https://en.wikipedia.org/wiki/Glob_(programming))
- [Man 7](https://man7.org/linux/man-pages/man7/glob.7.html)

Globbing is a mechanism used to expand wildcard patterns into matching filenames or paths. Is is widely used in many operating systems, and its usage also expanded to general string matching.

As it is focused on paths, it has a very limited syntax and cannot express complex patterns.

There are two kinds of symbols:

- **metacharacters**: 
    - `*`: matches any string of characters
    - `?`: matches any single character
- **ranges**:
    - `[<characters>]`: matches any single character listed within the brackets
    - `[!<characters>]`: matches any single character not listed within the brackets

Similarly to regex, `<characters>` may be either a list of individual characters or a range of characters specified using a hyphen, e.g., `[a-z]` matches any lowercase letter.