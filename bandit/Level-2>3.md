-ls to list all the files in the directory

-Try to cat "--spaces in this filename--" but get an error. "unexpected
argument '--spaces in this filename--'

- You also get a tip from the cat command:
		tip: to pass '--spaces in this filename--' as a value, use '-- --spaces in this filename--'

-Solution: cat -- "--spaces in this filename--"

What was the problem ? The shell uses space as an argument separator
			so, --spaces, ,in, ,this,.... are assumed to
			be separate arguments.

The quotes preserve the filename as a single argument, while -- tells cat to stop interpreting subsequent arguments as options.
