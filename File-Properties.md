<h2 align="center">Objective: Explain the use of file properties for storing important information.</h>

***
# Contents
  - [Purpose](#purpose)
  - [Structure](#properties_template)
    - [ID](#id)
    - [DESCRIPTION](#description)
    - [MATERIAL](#material)
    - [MANUFACTURING](#manufacturing)
    - [SUPPLIER](#supplier)
    - [STOCK#](#stock)
    - [COST](#cost)

## Purpose
File properties can be used to attach important information relevant to cad files. These properties can be displayed in drawing tables and title blocks. 

## Properties Template
We will use this file properties template to standardize properties and make it easier to view file properties. 

![image](https://github.com/VTAstrobotics/PHOENIX/assets/125409836/f406cb82-afce-44c1-be5f-5cfdcc35201d)
Using this naming system results in a file that looks like this

##ID
Subsystem Number: 
  - 01: Main scoring 
  - 02: Secondary scoring
  - 03: Drive/Chassis

Each subsystem will get its own file, but **the subsystem number still needs to be included**.

  ### AA
Assembly Number: The top level assembly for a sub system gets 00. Main assemblies within the top level assembly get 10, 20, 30…. Subassemblies within the main assemblies get non-zero digits in the one's place (eg. 11, 27, 32).

*I recommend making 10 the assembly that best defines the overall shape of the subsystem or that most other assemblies mount to like the frame assembly for the drive system.*

Example:

![Untitled document](https://github.com/VTAstrobotics/PHOENIX/assets/125409836/fbba0815-6d20-4908-835c-110eca4b310b)

Notice how the assembly tree structure (left) is mirrored in the file explorer. *10 points to whomever can tell me the two things I did wrong in this example*

<details>
<summary>Stock Parts</summary>
Purchased parts get a vendor number in place of a assembly number.

98 [McMASTER-CARR](https://www.mcmaster.com/)

97 [Andy Mark](https://www.andymark.com/)

96 [Flipsky](https://flipsky.net/collections/e-skateboard)

</details>

  ### PP
Part Number: Each part in an assembly gets its own number. Can be chronological or however makes sense. 

  ### II
Index Number: Used for extraneous circumstances. Leave out if not needed.

Examples:
  - Parts of assemblies being treated as parts, 
  - Different versions of the same part
  - Parts saved in different formats(.stp, .DXF, .PDF, etc.)

  ### Description
The description is there to tell people what a file is without opening it. A description does not need to be unique as long as this doesn't interfere with clarity.

Rules:
  - Descriptions cannot include "-" or spaces. Use "_" for spaces

  - Always put an "_" between the part (or index) number and the description

  - Keep descriptions short two to four words/numbers so they will fit in tables and title blocks. 

Recommendations:
  - The description should be a plane English description of the file that anyone with a reasonable technical background can understand (eg. BASE_PLATE or M4_SOCKET_HEAD)
  - All letters should be uppercase unless that would interfere with the meaning (eg mm, in, or letters in stock numbers) 
  - You do not need to include what assembly or subsystem the file is related to as this should be taken care of by the number.
  - For stock parts include the stock number at the end of the description for redundancy. 
