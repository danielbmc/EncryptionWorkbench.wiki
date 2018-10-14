# Validation
In this validation routine, the developer, which is me, and the client that is receiving the software will be running validation tests to ensure the system works in the way that it is intended. We have decided to use integration tests to ensure the whole program is tested at the same time. We will be using one input each, one for encryption and then we will be decrypting its output to ensure that we receive the original text. These will be put through the combination algorithm, this reduces time taken to test as all algorithms are tested simultaneously.

Name | Tested by | Encrypt/Decrypt | Input | Expected outcome | Actual outcome | Pass/Fail
--- | --- | --- | --- | --- | --- | --- 
**DevEnc1** | Developer | Encrypt | MyString | jqluwVBP | jqluwVBP | Pass
**ClientEnc1** | Client | Encrypt | TestMeNow | zrQhPwvhW | zrQhPwvhW | Pass
**DevDec1** | Developer | Decrypt | jqluwVBP | MyString | MyString | Pass
**ClientDec1** | Client | Decrypt | zrQhPwvhW | TestMeNow | TestMeNow | Pass

As you can see from the validation test table, each of the encryption/decryption methods carried out by both the client and I were successful which ensures that the produced product is valid.

# Performance
The client wanted to test how long the program took to encrypt/decrypt text before accepting the product, as they would not like to have to wait too long before getting the output, as this would not be necessary and could be avoided through making efficient changes to the code. I am using the combination algorithm for this as it would take the longest.

Name | Encrypt/Decrypt | Input | Time taken
--- | --- | --- | ---
**EncSpeed1** | Encrypt | ThisIsMyLongTestStringToEncrypt | Less than one second
**DecSpeed1** | Decrypt | wsBufqHrWjqluwVwvhWjqrOBPvLvlkW | Less than one second

As you can see from the performance test table above, the speed recorded was less than one second which is an optimum time for the client as there is no unnecessary waiting. However, these times will vary between computers as some computer specifications will run the algorithm slower. The client has confirmed that they are happy with the outcome.

# User acceptance
Once the client tested everything that they had intended to, I asked them multiple questions that will provide me with useful feedback that would be used at a later date for any changes that are necessary, and it is also a good indicator of how happy the client is with the final product.

The questions that I asked the client are as follows:
1. Do the encryption algorithms meet the required standards that you, the client, have given me, the developer?
2. Does the speed of which text is encrypted/decrypted suit your requirements?
3. Is the user interface simplistic and aesthetically pleasing?
4. Can you confirm that all encryption algorithms have been tried and tested and work the way intended?
5. Is the final product simplistic and easy to use?

The answers that the client provided me with are as follows:
1. The encryption methods exceed the requirements that I have set, and I am pleased with the outcomes
2. The speed of which the text is encrypted and decrypted are faster than required
3. The user interface is easy to understand, and it looks appealing to the user
4. I can confirm that all algorithms have been tried, tested and work the way that I have required
5. The final product is easy to navigate, understand and use

