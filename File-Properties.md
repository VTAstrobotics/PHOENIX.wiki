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
 - [Drawings and BOM](#drawings_and_bom)
 - [Customizing the Properties Tab](#customizing_the_properties_tab)

## Purpose
File properties can be used to attach important information relevant to cad files. These properties can be displayed in drawing tables and title blocks. 

## Properties Template
We will use this file properties template to standardize properties and make it easier to view file properties. The template shows up in the SOLIDWORKS task bar (the annoying thing that you can never get to go away) as shown below.

![image](https://github.com/VTAstrobotics/PHOENIX/assets/125409836/f406cb82-afce-44c1-be5f-5cfdcc35201d)

You can type properties in each field or use the drop down. **Use the drop down whenever possible for consistency**. If you find you're manually inputting the same thing repeatedly you can [modify](#customizing_the_properties_tab) the template to include it in the drop down. 
  ### ID

Put the first 8 characters of the file name here (see ID# in [[File Naming]].) **Make sure this matches the file name or you won't be able to find your file based on a bill of materials.

  ### DESCRIPTION

Put the description from the file name here (see Description in [[File Naming]].) **Make sure this matches the file name or you won't be able to find your file based on a bill of materials.**

  ### MATERIAL

For any part that is custom made specify the material. **Also take the time to assign the material in SOLIDWORKS**; this will save you or someone else time trying to figure out how much your subsystem weighs. The drop down list has materials that we commonly use and often have on hand so they are good choices. If you need to use a different material consider listing a [supplier](#supplier) and [part#](#part) for where appropriate stock can be bought. 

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
