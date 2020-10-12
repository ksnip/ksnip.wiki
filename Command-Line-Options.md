### Reading from stdin
Ksnip can read image data from stdin and open it accordingly. When passing images to ksnip via pipe, you need to use the dash `-` character instead of the path.

Example:

`$ magick logo: png:- | ksnip -`

or

`$ magick logo: png:- | ksnip -e -`