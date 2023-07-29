<h2 align="center">Objective: Explain the use of file properties for storing important information.</h>

***
# Contents
  - [Purpose](#purpose)
  - [Properties Template](#properties-template)
    - [ID](#id)
    - [DESCRIPTION](#description)
    - [MATERIAL](#material)
    - [MANUFACTURING](#manufacturing)
    - [SUPPLIER](#supplier)
    - [STOCK#](#stock)
    - [COST](#cost)
    - [NOTES](#notes)
 - [Drawings and BOM](#drawings-and-bom)
 - [Customizing the Properties Tab](#customizing-the-properties-tab)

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

  ### MANUFACTURING

Input what manufacturing method(s) is required to make a custom part. This will help for planning what parts need longer lead times creating To-Do lists. Don't need to put anything if it only requires basic hand tools, but anything that requires, machine shop access, lots of time, or expertise should be listed. 

  ### MATERIAL

For any part that is custom made specify the material. **Also take the time to assign the material in SOLIDWORKS**; this will save you or someone else time trying to figure out how much your subsystem weighs. The drop down list has materials that we commonly use and often have on hand so they are good choices. If you need to use a different material consider listing a [supplier](#supplier) and [part#](#part) for where appropriate stock can be bought. 

<details>
<summary>Pro Tip</summary>
It is always a good idea to consider a the stock a part will be made from. Don't design a .377" plate and make some one mill down a 7/16" plate just make it 3/8" in the first place. Stock with exotic dimensions might also be expensive and take longer to ship. Any subteam that goes over budget is a disgrace and their subteam lead should be relegated to writing wikis like a loser.
</details>

  ### SUPPLIER
If the part is purchased list who sells it. If someone puts your input in google the supplier's website should be the first result.

  ### STOCK#
This should be the part number or order text someone needs to find the information about this product or purchase it. If someone searches your input in the suppliers website this product should come up.

  ### COST
Put the per unit cost of any purchased part. Estimate the per unit cost for things ordered in bulk. The cost is not required for custom made parts, but feel free to estimate the cost of the stock to make it. **This doesn't need to be an exact cost it is just to give someone a general idea**. 

  ### NOTES
Put whatever here. Instructions for making the part. Special descriptions of how to buy it. Whatever. Keep in mind it get's put in the drawing title block so don't write an essay. 

  ## Drawings and BOM
All these custom properties can be put into drawing and table templates. 

Bill of Materials (BOM):

![image](https://github.com/VTAstrobotics/PHOENIX/assets/125409836/1a16c1b6-234d-4dbc-b68c-c5f9e68df1c4)

Title Block:

![image](https://github.com/VTAstrobotics/PHOENIX/assets/125409836/b07e46a1-c52e-4633-83c7-c83d80e7c9b8)

<details>
<summary>Propaganda</summary>
Look how nice that looks. Very clean and professional. We should always use drawings whenever possible to make jack happy.  
</details>