# Welcome to the PLCOpenStaticCodeAnalysis wiki!

## PLCOpen - Coding Guidelines

***

## Naming Rules

### N1 Avoid physical addresses
### N2 Define type prefixes for Variables
### N3 Define the names to avoid
### N4 Define the use of case (capitals)
### N5 Local names shall not shadow global names
### N6 Define an acceptable name length
### N7 Define naming rules for namespaces
### N8 Define the acceptable character set
### N9 Different element types should not bear the same name
### N10 Define name prefixes for user defined types

***
## Comment Rules

### C1 Comments shall describe the intention of the code
### C2 All elements shall be commented
### C3 Avoid nested comments
### C4 Comments may not include code
### C5 Use single line comments
### C6 Define comments language

***
## Coding Practices

### CP1 Access to a member shall be by name
### CP2 All code shall be used in the application
### CP3 All variables shall be initialized before being used
### CP4 Direct addressing should not overlap
### CP5 Applications shall be well designed
### CP6 Avoid external variables in functions and function blocks
### CP7 Error information shall be tested
### CP8 Floating point comparison shall not be equality or inequality
### CP9 Limit the complexity of POU code
### CP10 Avoid multiple writes from multiple tasks
### CP11 Manage synchronization among tasks
### CP12 Physical outputs shall be written once per PLC cycle
### CP13 POUs shall not call themselves directly or indirectly
### CP14 POUs shall have a single point of exit
### CP15 Read a variable written by another task only once per cycle
### CP16 Tasks shall only call program POUs and not Function Blocks
### CP17 Usage of parameters shall match their declaration mode
### CP18 Use of global variables shall be limited
### CP19 Usage of jump and return should be avoided
### CP20 Function block instances should be called only once
### CP21 Use VAR_TEMP for temporary variable declaration
### CP22 Select appropriate data type
### CP23 Define maximum number of input/output/in-out variables of a POU
### CP24 Do not declare variables that are not used
### CP25 Data types conversion should be explicit
### CP26 A global variable may be written only by one PROGRAM
### CP27 Avoid deprecated features
### CP28 Time and physical measures comparison shall not be equality or inequality

***
## Language practice

### L1 Define indentation
### L2 (FBD) Avoid assignments of intermediate results within networks
### L3 (FBD) Define maximum complexity of single network
### L4 (LD) A coil should not be followed by a contact
### L5 (LD) Define maximum rung complexity
### L6 (SFC) Closing divergent paths 
### L7 (SFC) Do not program an SFC action block in SFC
### L8 (SFC) Define maximum complexity
### L9 (ST) Define general formatting rules
### L10 (ST) Usage of CONTINUE and EXIT instruction should be avoided
### L11 (ST) Define the maximum line length
### L12 (ST) Loop variables should not be modified inside a FOR loop
### L13 (ST) FOR loop variable usage should not be used outside the FOR loop
### L14 (ST) Passing parameters should be clear
### L15 (ST) Use parenthesis to explicitly express operation precedence
### L16 (ST) Define the use of tabs
### L17 (ST) Each IF instruction should have an ELSE clause

***
## Misc

### E1 Dynamic memory allocation shall not be used
### E2 Pointer arithmetic shall not be used
### E3 Some comparator instructions shall not be used for pointers or reference manipulation

***










