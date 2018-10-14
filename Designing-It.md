# Pseudocode
I am going to show the pseudo code for each type of encryption, Reversal, Substitution and Composite encryptions below.

## Reversal Encryption

    Retrieve input from the user
    Convert string to a character array
    Reverse the sequence of elements in the array
    Convert back to a string
    Display to the user

## Substitution Encryption
    Get the user’s input
    Create a dictionary which will contain the substitution details
    Set the key to the alphabet and the pair to the alphabet shifted by three places
    For each character in the user’s input:
    	        Find the shifted pair associated with the letter and replace it
    Output the final substituted string to the user

## Combination Encryption
    Get the user’s input
    Create a dictionary which will contain the substitution details
    Set the key to the alphabet and the pair to the alphabet shifted by three places
    For each character in the user’s input:
    	        Find the shifted pair associated with the letter and replace it
    Save the final substituted string in a variable for later use
    Convert string to a character array
    Reverse the sequence of elements in the array
    Convert back to a string
    Display to the user

# User Interface Design

![Storyboard Sketch](https://image.ibb.co/jqjzjU/word.jpg)
As you can see from the rough sketch for the design of my user interface, there is a title at the top of the screen and an input box for the user to type the input into. Below these are the different types of encryption/decryption algorithms that can be selected from, these are radio buttons, so this means that multiple algorithms cannot be chosen at the same time. Next are two more textboxes which are used to output the final encrypted/decrypted text, a text box is used instead of a label as you can copy and paste information from a text box. Finally, there are two buttons at the bottom which are where the user will choose whether they want to encrypt/decrypt their text.

# Tests
## Reversal encryption
### Test one:
	Input: “Hello world”
	Expected output: “dlrow olleH”
### Test two:
	Input: “This is a test”
	Expected output: “tset a si siht”
### Test three:
	Input: “Encryption”
	Expected output: “noitpyrcnE”
## Substitution encryption
### Test one:
	Input: “Hello world”
	Expected output: “Khoor zruog”
### Test two:
	Input: “This is a test”
	Expected output: “Wklv lv d whvw”
### Test three:
	Input: “Encryption”
	Expected output: “HqfuBswlrq”
## Combination encryption
### Test one:
	Input: “Hello world”
	Expected output: “gourz roohK”
### Test two:
	Input: “This is a test”
	Expected output: “wvhw d vl vlkW”
### Test three:
	Input: “Encryption”
	Expected output: “qrlwsBufqH”



