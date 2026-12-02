Problem: Find the password in a file named data.txt. The password is next to the word 
	"millionth"


Solution: To read the content of a file we use cat. We could use cat and try to find the
		word millionth and look for the password next to it by tracking every line 
		with our eyes. Or, we could use: cat data.txt | grep "millionth"

cat will read the content of data.txt

 | (which is called a pipe) sends the output of cat into another command

 grep "millionth" searches the input for lines containing the word "millionth"
 and prints the matching lines. 
