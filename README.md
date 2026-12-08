# EX-NO-7-Implement-DES-Encryption

## Aim:

To use the Data Encryption Standard (DES) algorithm for a practical application, such as securing sensitive data transmission in financial transactions.

## ALGORITHM:

1. DES is based on a symmetric key encryption technique that encrypts data in 64-bit blocks.
2. DES uses a Feistel network structure with 16 rounds of processing for encryption.
3. DES has a 64-bit key, but only 56 bits are used for encryption (the remaining 8 bits are for parity).
4. DES applies initial and final permutations along with 16 rounds of substitution and permutation transformations to produce ciphertext.

## Program:

    #include <stdio.h>
    #include <string.h>
    #include <openssl/des.h>

    int main()
    {
    DES_cblock key = {'1','2','3','4','5','6','7','8'};
    DES_key_schedule schedule;

    DES_cblock input = {'S','E','C','U','R','E','!','!'};
    DES_cblock encrypted, decrypted;

    DES_set_key_unchecked(&key, &schedule);

    DES_ecb_encrypt(&input, &encrypted, &schedule, DES_ENCRYPT);

    printf("Original Message: %.*s\n", 8, input);

    printf("Encrypted Message: ");
    for (int i = 0; i < 8; i++)
        printf("%02X", encrypted[i]);

    DES_ecb_encrypt(&encrypted, &decrypted, &schedule, DES_DECRYPT);

    printf("\nDecrypted Message: %.*s\n", 8, decrypted);

    return 0;
    }
 



## Output:
<img width="716" height="732" alt="image" src="https://github.com/user-attachments/assets/353ee49f-84fa-4395-8a18-1c41ad3143dd" />


## Result:
  The program is executed successfully.

