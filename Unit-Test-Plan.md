### 1. Overview
This document describes the Unit Test Plan for the PSA Boot Beta project. 
PSA Boot is a secure bootloader project designed and implemented according to PSA Trusted Boot Spec (TBD, write the exact name of the spec with the version). The unit tests must consider requirements from the spec.
There could be also testing cases defined by the programmer such as Positive, Negative, Corner, etc.

### 2. Test Cases

***

#### 2.1. Positive Test Cases
##### 2.1.1 Decryption with Valid Package: 
> In this case, we use a valid package that is encrypted with the encryption key. In this case, the decrypted image must be the same as the expected plain image value.
##### 2.1.2 Authentication with Valid Package: 
> In this case, we use a valid package that is signed with the signing private key. In this case, the image must be authenticated using the signing public key. 

***

#### 2.2. Negative Test Cases
##### 2.2.1 Decryption with Invalid Image: 
> In this case, we use an invalid package which is not encrypted with the encryption key. In this case, the decrypted image must not be the same as the expected plain image value. 
##### 2.2.2 Decryption with Invalid IV: 
> In this case, we use an invalid package that has an invalid IV(Initialisation Vector). In this case, the decrypted image must not be the same as the expected plain image value. 
##### 2.2.3 Decryption with Invalid Signature: 
> In this case, we use an invalid package that has an invalid signature. In this case, the decrypted image must not be the same as the expected plain image value. 
##### 2.2.4 Decryption with Invalid Prefix:
> In this case, we use an invalid package that has an invalid prefix. Prefix means that a unique word given by an author. In this case, the decrypted image must not be the same as the expected plain image value. 
##### 2.2.5 Decryption with Wrong Size:
> In this case, we use an invalid package that has a wrong size. In this case, the decrypted image must not be the same as the expected plain image value. 
##### 2.2.6 Authentication with Invalid Signature:
> In this case, we use an invalid package that has an invalid signature. In this case, the image must not be authenticated using the signing public key.
##### 2.2.7 Authentication with Wrong Size:
> In this case, we use an invalid package that has a wrong size. In this case, the image must not be authenticated using the signing public key.

**TBD**: Please add more negative test about decryption and authentication here

***
