### 1. Overview
This document describes the Unit Test Plan for PSA Boot Beta project. 
PSA Boot is a secure bootloader project designed and implemented according to PSA Trusted Boot Spec (TBD, write the exact name of the spec with the version). The unit tests must consider requirements from the spec.
There could be also test cases defined by the programmer such as Positive, Negative, Corner etc.

### 2. Test Cases
#### 2.1. Positive Test Cases
##### 2.1.2 Decryption with Valid Package: 
In this case, we use a valid package which is encrypted with the encryption key. In this case, the decrypted image must be the same with the expected plain image value. 

#### 2.2. Negative Test Cases
##### 2.2.2 Decryption with Invalid Package: 
In this case, we use an invalid package which is not encrypted with the encryption key. In this case, the decrypted image must not be the same with the expected plain image value. 
##### 2.2.2 Decryption with Invalid IV: 
In this case, we use an invalid package which has invalid IV(Initialisation Vector). In this case, the decrypted image must not be the same with the expected plain image value. 