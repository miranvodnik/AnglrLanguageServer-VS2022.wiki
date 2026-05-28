# Getting Started
## Installation
It is necessary to install two components:
- NuGet package **AnglrMSBuildTasks** which provides MSBuild integration of Anglr Compiler. This component is absolutely necessary, since without compiler there is no generated code used to construct compiler.
- VSIX extension **AnglrLangExtension** provides editor features like syntax and semantic coloring, go to definition, hover effects, etc. It also provides debugging features for real time debugging of constructed compiler. However, this component is not absolutely necessary if we don't need features mentioned previously.
### Installing NuGet package AnglrMSBuildTasks
The easiest way is to install it directly from Visual Studio NuGet tool window:
- open your Visual Studio project or solution
- select project in Solution Explorer
- using context menu for that project activate button **Manage NuGet Packages...**
- the NuGet tool window appears
- make sure that **nuget.org** is in the **Package source** window
- select **Browse** tab
- enter **AnglrMSBuildTasks** (or just **Anglr**) in the **Search** field
- in the list that appears, select the **AnglrMSBuildTasks** package.
- select the latest version of the package
- press Install and confirm all additional actions.

The NuGet package AnglrMSBuildTasks is now installed. With this, you have obtained the Anglr compiler, which is integrated into Visual Studio via the MSBuild system.

❗If you entered only **Anglr** in the Aearch field, several Anglr NuGet packages appear. The AnglrMSBuildTasks package depends directly or indirectly on all of them. So be careful to choose the right one, otherwise you may load functionality that is not complete.
### Installing VSIX extension AnglrLangExtension
Similar to the NuGet package **AnglrMSBuildTasks**, the VSIX extension **AnglrLangExtension** is also easiest to install through Visual Studio. However, this installation, unlike in the previous case, is carried out for **all** Visual Studio projects.
- Run Visual Studio.
- Invoke **Extension Manager** tool window (**Extensions -> Manage Extensions...**)
- select **Browse** tab
- In **Search** field enter **AnglrLangExtension** (also **Anglr** will sufice)
- VSIX extension **AnglrLangExtension** is listed.
- Push **Install** button next to extension name
- **Close** all instances of **Visual Studio**.
- a window of the **vsixinstaller** application appears.
- Push **Install** button and the installation process begins
- when the installation is finished, **restart Visual Studio**
- open arbitrary .anglr file. Colored text must appear.
- to activate additional functionalities open Anglr tool window: **View -> Other Windows -> Anglr Explorer**

Anglr tool window contains different tabs:
- **Anglr Explorer** contains a list of all opened .anglr files. It offers us a structured view of these files.
- **State View** contains a list of push down automata for all open .anglr files
- **Debug Panel** contains information about the settings for debugging parsers that were generated with the Anglr compiler. There can be several of them at the same time.
## First Anglr File
Let's say we have a file that contains a list of people: their first names, last names, and addresses. The data about each person is enclosed in curly braces and separated by commas. For example:

```

{"name-1", "surname-1", "street-1 city-1"}  
{"name-2", "surname-2", "street-2 city-2"}  
...  
{"name-n", "surname-n", "street-n city-n"}  

```

Each piece of data is basically a triple of strings. We would like to present this data in a more user-friendly form, for example:

```

1.
Name and Surname: name-1 surname-1  
Address: street-1 city-1  

2.
Name and Surname: name-2 surname-2  
Address: street-2 city-2  

...  

n.
Name and Surname: name-n surname-n  
Address: street-n city-n  

```

Typical workflow to achieve this task is:
- define a grammar that describes the syntactic and lexical rules of data and save it in an `.anglr` file.
- compile `.anglr` file with Anglr compiler. Anglr compiler creates a syntax analyzer (parser), a lexical analyzer (lexer), semantic triggers, an example of simple usage, etc.
- write conversion program. To start, you can use the generated example.
- add semantic methods (events invoked when semantic triggers are fired) for data conversion in your program.
- Using a syntax-tree visitor, convert the data into a new form. This method recursively visits every node in the tree. At each node, semantic triggers are activated, which execute predefined events.

#### Define Grammar
Typical workflow to define any grammar for use with Anglr compiler is:
- Define the basic building blocks of text. These are parts of the text that are indivisible, atomic. We call them terminal symbols.
- define the internal structure of terminal symbols. The internal structure is defined with the help of regular expressions
- define a scanner (can be more than one), which is able, based on information about the internal structure of terminal symbols, to extract them from the source text.
- define lexical analyzer. A lexical analyzer is a list that is composed of one or more scanners that were defined in the previous step.
- Finally, we also define the syntax analyzer. It is composed of syntax rules, in which terminal symbols can also appear. All the syntax rules together form a grammar.

The order of these steps is not important. Likewise, it does not matter in what order this information is found in the .anglr file.

The mentioned workflow is essentially a rough outline of the contents of the .anglr file, which is actually composed of several semantically different parts:
- **general part**: this section contains general information that is important for the entire .anglr file.
- **declaration part**: this section contains definitions of terminal symbols and regular expressions
- **scanner part**: this section contains definition  of scanner
- **lexer part**: this section contains definition of lexical analyzer
- **parser part**: this section contains definition of grammar, which is used to implement parser (syntax analyzer) for our data, actually for our language.

❗The parser implemented by the grammar defined in the **parser part** is a parser for our language, not just for a given example. Our language consists of all possible lists of people, which are composed in the manner described at the beginning.

Now it is time to start with the actual work.

First, let's define the declarative part.

In the original text, there are: strings, curly braces, and commas. These are our terminal symbols. The rest are separators. Terminal symbols have their own names. It is best for these names to reflect the actual situation. If a terminal symbol represents the character {, let's call it left-bracket, not, for example, character-nr-1 or something similar. The problem arises with strings. Their internal structure is the same. They are all composed of a sequence of characters between double quotes, and they are used to input the content of a first name, last name, and address. Therefore, a terminal symbol that represents a string can be called text-info.

### Definition of Terminal Symbols and associated Regular Expressions

### Definition of Scanner

### Definition of Lexer

### Definition of Parser

## Building the Project
## Troubleshooting Setup
