# UNDER CONSTRUCTION

As an alternative you can also select a SSH Key Pair. The motivation for using public key authentication over simple passwords is security. Public key authentication provides cryptographic strength that even extremely long passwords can not offer. With SSH, public key authentication improves security considerably as it frees the users from remembering complicated passwords (or worse yet, writing them down).

To make the execution of the steps clearer to you, the two Key Pair configuration ways are shown below.

## 1. Use Keys from Device and MBP Computer

To start the registration it is needed the Public RSA Key and the Private RSA Key. 

* Public RSA Key:

    In command Prompt:

      > ` ls ~/.ssh`

      > cat ~/.ssh/id_rsa.pub

    Then copy the Key which will be printed in Command Prompt.

    For details of how to configure your device to enable passwordless SSH access, take a look in the [raspberrypi.org tutorial](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md).

* Private RSA Key:

    In command Prompt:

      > ` ls ~/.ssh`

      > cat ~/.ssh/id_rsa

    Then copy the Key which will be printed in Command Prompt.

In MBP add them in `Main Navigation` &rarr; `Key Pairs` &rarr; press the `'+' button`.


## 2. Generate a new key pair from MBP
