Problem: To find the only human readable file in the inhere/ directory


Solution: We could cat all the files and find our file but we are 
		going to use the most effective method.

	-If you type file file1.txt, it gives you what kind of file it is.
	ASCII if it is text or data if it is a binary(executable)


	-we could apply the file command to every file but we can still
	use an even more effective method.

	-That effective method would be to combine file and find.
	The command would "find" every file and apply the "file"
	command to it. Result: A list of all files and their content type


	find . -type f -exec file {} +

	the file whose type is ASCII is the human readable one.

	We use cat -- -file07 to view its content. And there you have it.
