We use ImageMagick for creating `.rgf` files. There has been support for this format in ImageMagick since 2013, however, there were a couple bugs when writing files. As a result, you need ImageMagick `>= 7.0.2-7` or `>= 6.9.5-5` to work correctly. Ev3dev also ships patched older versions for Debian jessie and Ubuntu xenial (available in the http://archive.ev3dev.org repositories).

To convert any image to a `.rgf` file, just use the ImageMagick `convert` command.

    convert image.png image.rgf

