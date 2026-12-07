Problem: The password is rotated using a the rot13 algorithm.

Solution: We could 'cat' out the content of data.txt but we would miss the opportunity to 
	use tr.

	cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'

This is how i make sense of it:
A B C D E F G H I J K L M N O P Q R S T U V W X Y Z a b c d e f g h i j k l m n o p q r s t u v w x y z

N O P Q R S T U V W X Y Z|A B C D E F G H I J K L M|n o p q r s t u v w x y z|a b c d e f g h i j k l m

The first sub-set: A-Z -> uppercase alphabet.
The second sub-set: a-z -> lowercase alphabet

First sub-set: N-ZA-M -> uppercase ROT13 mapping
Second sub-set: n-za-m -> lowercase ROT13 mapping.
