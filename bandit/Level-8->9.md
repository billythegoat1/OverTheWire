Problem: The password for the next level is stored in data.txt and is 
	the only line that occurs only once.(The only unique line)

Solution: sort data.txt | uniq -u

Explanation:
 		Manually reading every line is almost 
		impossible. So, we are now talking about the only solution
		to this. 
sort data.txt sorts the contents of the file alphabetically, placing 
identical lines next to each other.

| (pipe) sends the output of sort into the next command.

uniq -u filters the sorted output and prints only lines that occur
exactly once.

uniq is particularly useful when working with sort because it compares consecutive lines.
 Sorting first ensures that identical lines are next to each other. Kinda
 like Batman and Robin. 

