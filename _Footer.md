### SWE20001 Pass/Credit Project

# Project Coding Standard

## Integrated Development Environment (IDE)
For this project the team is strongly recommended to use **Visual Studio 2019** or later as this allows for required unit testing and appropriate plugins that will be required for this projects development life cycle. 

## Naming Conventions
To provide a standard set of protocols developers will follow the coding conventions recommended popularly implemented in the industry by C# developers which includes the following: 

* **Private Fields - ** '_' + Lower Camelcase _(i.e. _privateField)_
* ** Public/Protected/Internal Fields - ** Upper Camelcase _(i.e. MyField)_
* **Local Variables - ** Lower Camelcase _(i.e. localInt)_
* **Parameter - ** Lower Camelcase _(i.e. parameterName)_
* **Class - ** Upper Camelcase _(i.e. MyCounterClass)_
* **Method - ** Upper Camelcase _(i.e. MyMethod)_
* **Interface - ** 'I' + Upper Camelcase _(i.e. IMyInterface)_
* **Property- ** Upper Camelcase _(i.e. MyProperty)_

## Indentation 
Proper indentation should be applied throughout documents, every time a line of code is indented within {} it should be indented a further 3 spaces or 1 tab (8 spaces) compared to its predecessor outside of the {}.

## Layout 
### Braces/Curly Brackets ({})
When a Method, Class or set of statements is declared the initial { will be located on the same line as the reason for it being there, however no further code will be permitted on that line and must be entered on the next line. 

if (i == 7) {
   i * 8;
   return i;}
