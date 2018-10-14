# Brief

In this project I will set out the requirements for an application which will process an input of information and perform three different forms of encryptions and provide an output of those encryptions. The Encryption Workbench prototype will be for the independent agency which requires such an application. The requirements of the application will include functional and non-functional requirements which will be outlined after conducting a number of interviews with the customer to give us an idea of what the application should look like, what it will require and what it will be used for etc. This will provide us with the appropriate information we require in order to create a corresponding specification that will not only meet all the requirements but will exceed the expected outcome by the customer. This provides the customer with an excellent application and will improve the likeliness of them coming to us again for the development of another application. The only drawback to doing this, is it is time consuming and costly but it is worth it as it improves our customer satisfaction levels and results in a pleased customer. We will release a questionnaire to the customer, it will be issued to all the appropriate people i.e. Those who are directly involved in the requesting of the application. This way we can eliminate the limited response we can sometimes receive from people. We will have someone oversee this whole process to ensure there are no issues and help to resolve any human errors which can arise.

# Scope of the Project

The application will take a total of 6 weeks to develop and test the entire encryption workbench. We have evaluated the work which is required in this project and can safely say that it will be completed by this deadline, it may even be completed before and if so we will spend the extra time testing the application to its fullest to eliminate any possible issues completely. As there is no way of identifying every possible type of user for the application, we will create multiple different scenarios from different types of users to ensure that a wide range of user are covered with the application. In the scenario the user will be a customer wanting their data encrypted, so we need to account for every possible type of data which could be input into the application and be able to output a secure encryption and also be able to decrypt it as well. I will also specify all the possible behaviours of the system and their relationships with the inputs and outputs of the application.

# Requirements

The application will be required to perform 3 different types of encryptions from a given input and output them to a text box and it will also be required to perform the corresponding 3 decryptions and output the decrypted data in a text box. These encryptions and decryptions must match, if they do not match the decryption will not output the message which was input by the user correctly.

# Encryption/Decryption Operation – Type 1

The first type of encryption operation will be a reversal. This is where the data which was input by the user will be reversed. E.g. 
Input: Hello There
Encryption: erehT olleH

# Encryption/Decryption Operation – Type 2

The second type of encryption will be a substitution method. This is where each letter will be substituted with a different letter. The rule in my application will be n=(n+3), this means that ever letter will be replaced by the 3rd next letter in the alphabet. After this method of encryption, the following would be the result. E.g. 
Input: Hello There
Encryption: Khoor Wkhuh

# Encryption/Decryption Operation – Type 3

The third type of encryption will be the previous two types of encryptions combined. First the data will go through the substitution encryption, then the reversal encryption will be performed. Therefore the data will be replaced by the 3rd letter next in the alphabet and then it will be reversed. This is quite a secure method of encryption however there are far more advanced encryptions available now-a-days. After this final method of encryption, the following is an example of what would happen. E.g. 
Input: Hello There
Encryption: huhkW roohK

# Platform to be Used

The platform I will be using to design the user interface and code the application is Visual Studio. This will provide me with adequate tools to develop a fully functional Encryption Workbench. The language I will develop the application in will be C# as it is simple and quick and allows complex processes to be used which is good for an encryption workbench. The fact that this language is quick will also contribute to ensuring the project is completed by the deadline as promised.   

# Data Flow

The following is the flow of data which will be inside the application to encrypt and decrypt the data and display the outputs.
![Data Flow](https://image.ibb.co/es69Jp/word.jpg)

# Functionality

The following is the explanation of how each type of encryption will function in the application based on 5 different things: Name, Inputs, Source, Function, Outputs.

## Reversal Encryption

Name: Reversal
Inputs: A string provided by the user
Source: A text box in the user interface
Function: Text will be reversed
Outputs: Encryption will be displayed in a text box in the user interface

## Substitution Encryption

Name: Substitution
Inputs: A string provided by the user
Source: A text box in the user interface
Function: Letter will be substituted with letter 3 places after it in the alphabet
                (E.g. a-d, b-e)
Outputs: Encryption will be displayed in a text box in the user interface

## Combination Encryption

Name: Combination
Inputs: A string provided by the user
Source: A text box in the user interface
Function: Text will be substituted and then it will be reversed
Outputs: Encryption will be displayed in a text box in the user interface

# User Interface

The following image is a screenshot of my user interface, this what the user will see when they load the application. This is where the user will input their data and read the encryption and decryption output.

![UI](https://image.ibb.co/g7X5r9/word.jpg)
