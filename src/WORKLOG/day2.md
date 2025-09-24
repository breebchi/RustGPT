Understanding the main function :
it starts by defining pretraining phrases, and training phrases
it then enters a loop and goes through the pretraining phrases : for each item of the pretraining vector it enters a new loop, it splits it into words with the whitespace as a separator.
Now enter a new loop over characters of the word
We define mutable current string 
Check if the character is asci punctuation
(I find that these inner loops are not efficient. There should be a better way to do it)
we insert this punctuation char into our vocab_set
if current string is not empty, we insert a clone of current into vocab_set and we clear current
Else if not a punctuation char, we push the char onto current, 
then leave the chars loop back into the words loop, 
if current is not empty, we push current itself, not a clone, into vocab_set.:

What we just did, we went through chars of the word, we build current with chars until puntucation, then we pushed a clone on vocab set. At the same time we added punctuation to the vocab_set.
Once we are done with th4 word loop, we push the last current onto the vocab_set.

Then we do the same looping through chat training data and add to our vocab_set.

Then we create a vocab of type llm:Vocab from our vocab_set.

Based on this vocab variable, we create an embeddings variable.
We also create 3 transformer blocks, and output projection
then we create a the llm with these as arguments : Vocab as the first one, and a vec of the boxed (heap memory allocated) blocks, embeddings and output projection

Then we run a test case : we predict, train with pretraining data, then train with training chat data then we predict again

Last, start a loop to watch for user input, read it, trim it, then predict and print output.
If exit is entered, exit loop.





