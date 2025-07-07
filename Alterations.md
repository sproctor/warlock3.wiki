Alterations currently handle a few things: ignores, replacements, and movement of lines to other windows.

It is suggested to use the most exact pattern possible, but you can use wildcards.

Ignore:

You hear a sound like a child weeping as a white glow separates itself from the werebear's body and rises into the heavens.
* You hear a sound like a child weeping as a white glow separates itself from the .* body and rises into the heavens.
* ^You hear a sound like a child weeping as a white glow separates itself from the [A-Za-z]+'s body and rises into the heavens\.$
* ^You hear a sound like a child weeping as a white glow separates itself from the \w+'s body and rises into the heavens\.$

Utilizing a resource like [https://regexr.com/](https://regexr.com/) or [https://regex101.com/](https://regex101.com/)  is also suggested.