AIM:-

To write and execute an Assembly language program for finding the square of a given data using 8051 microcontroller in Keil software.

APPARATUS REQUIRED:-

Personal computer

Keil μVision IDE

ALGORITHM:-

1.Enter the Assembly language program.

2.Provide the input value to Port 0 (P0).

3.Execute the program.

4.The output square value is stored in Port 2 (P2).

PROGRAM:-

ORG 0000H

MOV R0,#50H ; R0 points to memory location 50H

MOV A,@R0 ;  Load first number into A

MOV B,@R0 ;Load same number into B (for multiplication)

MUL AB ;A * B → result in A (low byte) and B (high byte)

INC R0 ;Move to next memory location (51H)

MOV @R0,A ;Store result low byte at 51H

END

OUTPUT:-

![WhatsApp Image 2026-02-23 at 09 40 15](https://github.com/user-attachments/assets/f80c5155-1f76-4024-83db-5427db48ab6a)

RESULT:-

RESULT
Thus, the square of the given data is calculated using 8051 Keil.

AIM:-

To write and execute an Assembly language program for finding the cube of a given data using 8051 microcontroller in Keil software.

APPARATUS REQUIRED:-

Personal computer

Keil μVision IDE

ALGORITHM:-

1.Enter the Assembly language program.

2.Provide the input value.

3.Execute the program.

4.The output cube value is stored in a memory location.

OUTPUT:-

CUBE OF THE GIVEN NUMBER

ORG 00H

MOV R0,#50H ; R0 → address 50H

MOV A,@R0 ; A = value at 50H

MOV B,A ; B = same value

MUL AB ; A*B → square, result in A(low), B(high)

MOV B,@R0 ; B = original value again

MUL AB ; multiply again (A * original value)

INC R0

MOV @R0,A ; store low byte result at 51H

INC R0

MOV @R0,B ; store high byte result at 52H

END

OUTPUT:-

![WhatsApp Image 2026-02-23 at 09 40 34](https://github.com/user-attachments/assets/ef8243cb-21e5-4903-8afd-1912fb7c25ce)

RESULT:-

Thus, the cube of the given data is calculated using 8051 Keil.







