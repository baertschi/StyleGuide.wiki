# Coding Standard
* Author: [T.Meerstetter](https://github.com/ST3tter)

To ensure a common coding style in the software some rules are defined.

_**! This Guidelines are still under construction !**_

#Overview

 Acronym | Description
:------:|---------
 l | **l** ong - 32 bit variable
 s | **s** hort - 16 bit variable
 c | **c** har - 8 bit variable
 u | **u** nsigned - e.g. ul = unsigned long
 e | **e** numeration
 p | **p** ointer - e.g. pl = pointer to long
 v | **v** oid - functions with no return type
 prv | **pr** i **v** ate - File intern functions
 os | **o** perating **s** ystem - RTX Thread functions
######_Table: Prefix acronym list_


#Naming Conventions


##Variables
####Prefix
Variables which are visible outside of a function follow these rules: 

* Variables of type **uint32_t** are prefixed **ul**, where the '**u**' denotes 'unsigned' and the '**l**' denotes 'long'.
* Variables of type **uint16_t** are prefixed **us**, where the '**u**' denotes 'unsigned' and the '**s**' denotes 'short'.
* Variables of type **uint8_t** are prefixed **uc**, where the '**u**' denotes 'unsigned' and the '**c**' denotes 'char'.
* Variables of **non stdint** types are prefixed **x**.
* **Unsigned** variables of non stdint types have an additional prefix **u**.
* **Enumerated** variables are prefixed **e**
* **Pointers** have an additional prefixed **p**, for example a pointer to a uint16_t will have prefix pus.

* **Function intern** variables don’t need these prefixes, but they should have meaningful names.

####Case Sensitivity

* Variables **start** with a **lowercase** letter.
* Every **new word** in the name starts with an **uppercase** letter
 
 Example: `uint32_t ulTestVariable` or with no prefix (function intern variable):  `uint32_t testVariable`

##Functions
####Prefix
* File scope static (**private**) functions are prefixed with **prv**.
* **API functions** are prefixed with their **return type**, as per the convention defined for variables, with the addition of the prefix **v** for **void**.
* Keil **RTX functions** (thead initialisation) are prefixed with **os** for operating system

####Case Sensitivity

* All functions start with the lowercase prefix
* Every new word in the name starts with an uppercase letter , just like variables

  Example:
  ```C
  void prvFunctionName(uint32_t ulInput)
  {
      ...
  }
  ```
  ######_Code: Example of a function_

##Defines
* Defines are all written in **upper  case ** letters and are **separated** with an **underscore**
* **Global** used defines are located in the **header files**.
* Only **file intern** used defines are located in the **source file**. 

  Example:

  ```C
  #define DEFINE_NAME "Name"
  ```
  ######_Code: Example of a define_


##Macros

* Macros are **prefixed** with a lower case indicator of the macros **origin file**.
* After the prefix all letters are upper case and are **separated** with an **underscore**

  Example:

  ```C
  #define ledGPIO_HIGH(a,b) 	a->BSRRL = b
  ```
  ######_Code: Macro to set a LED GPIO, located in the led.c/.h file._


#Style Guide

##Headers

Every souce- / headerfile or function has a [Doxygen](http://www.stack.nl/~dimitri/doxygen/) conform comment header with a short description and some other information. The Header files used in this software are located in extern Gists (see section below).

Example:

```C
/***********************************************************************/
/* Function:  prvFunctionName                                          */
/***********************************************************************/
/*! \brief Short description of the function
*
* Function : More detailed description of the function
*
* \param[in] ulInput  Comment for parameter1
*
* \return None
*
* \author Name
*
* \version 0.0.1
*
* \date dd.mm.jjjj Function created
*
************************************************************************/
void prvFunctionName(uint32_t ulInput)
{
    ...
}
/* *********************************************************************/
/* End      :  prvFunctionName                                         */
/* *********************************************************************/
```
######_Code: Example of a function header_

####Gists

* [Datatypes](https://gist.github.com/ST3tter/d055180dcb65322c38dc)
* [Headerfile](https://gist.github.com/ST3tter/1a40350d5b9eec7dbaa9)
* [Sorcefile](https://gist.github.com/ST3tter/4e84c41baf1bc806df41)
* [function](https://gist.github.com/ST3tter/3bfbaf721e54e9ea4af4)


##Comments

/* Comments are made like this */

only use double slash (//) comments for commenting out code parts


##Layout
