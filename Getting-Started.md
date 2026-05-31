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

#### Defining Grammar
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

First, let's define the declaration part.

##### Declaration Part

In the original text, there are: strings, curly braces, and commas. These are our terminal symbols. There must be no other symbols in the text except white space and new line characters.

Terminal symbols have their own names. It is best for these names to reflect the actual situation. If a terminal symbol represents the character '{', let's call it left-bracket, not, for example, character-nr-1 or something even more bizarre. The problem arises with strings. Their internal structure is the same, it doesn't matter what they represent. They are all composed of a sequence of characters between double quotes, and they are used to input the content of a first name, last name, and address. Therefore, a terminal symbol that represents a string can be called text-info or simply string since string is not reserved word in Anglr.

Similarly, but not necessarily, we also define regular expressions, which we use to extract terminal symbols from the source text. Regular expressions are defined with named values. We define them by first stating their name and then their value. The value must represent a valid regular expression, otherwise the Anglr compiler will report an error.

Now we know the declaration part well enough to be able to assemble its content:
```
%declarations PeopleDcl
%{
    %terminal
    {
        left-brace    '{'
        right-brace   '}'
        comma         ','
        text-info
    }
    %regex
    {
        left-brace-RE    \{
        right-brace-RE   \}
        comma-RE         \,
        text-info-RE     \"([^"]|\"\")*\"
    }
%}

```
Upon viewing at the code above, we notice the following:
- declaration part is composed of reserved word %declarations, followed by its name (PeopleDcl in this case), followed by opening %{ and closing %}
- In between are definitions of terminal symbols and regular expressions.
- terminal symbols are defined between reserved word %terminal, opening { and closing }
- similarly are regular expressions defined between reserved word %regex, opening { and closing }

##### Scanner Part
This is the part of the .anglr file where we define the scanner. We define it simply by listing, one after another, all the regular expressions that it will use to extract terminal symbols from the source text. However, this is not enough. Behind every regular expression that is used, there must be an action (their explanation follows) that tells the scanner what to do with the piece of source text it has identified using the given regular expression. The scanner for our case looks like this:
```
%scanner PeopleScan
%{
{left-brace-RE}
    terminal left-brace
{right-brace-RE}
    terminal right-brace
{comma-RE}
    terminal comma
{text-info-RE}
    terminal text-info
.
    skip
%}
```
Looking at the code above, we notice the following:
- The outer frame of the scanner definition is similar to the frame of the declaration part. It is composed of reserved word %scanner, followed by scanner name (PeopleScan in this case), followed by opening %{ and closed by %}. The definition of a scanner is basically a switch statement. We read it like this:
- if the extracted piece of text **matches** the regular expression **left-brace-RE**, **return** the terminal symbol **left-brace**.
- if the extracted piece of text **matches** the regular expression **right-brace-RE**, **return** the terminal symbol **right-brace**.
- if the extracted piece of text **matches** the regular expression **comma-RE**, **return** the terminal symbol **comma**.
- if the extracted piece of text **matches** the regular expression **text-info-RE**, **return** the terminal symbol **text-info**.
- otherwise **reject** a piece of text (in our case a single character) and **repeat** the search.

Pay attention to the notation of regular expressions. They are entered in this form: {regular-expression-name}. however, it would still be okay if you entered them by virtue of their values, e.g:
```
%scanner PeopleScan
%{
\{
    terminal left-brace
\}
    terminal right-brace
\,
    terminal comma
\"([^"]|\"\")*\"
    terminal text-info
.
    skip
%}
```
In a case like this, it really doesn't matter. In more complex cases, where more complex regular expressions are composed of simpler ones, it is better to use the first form, otherwise the expressions become stretched out and incomprehensible.```

In this case, we used two most common scanner actions: terminal and skip. There are also other scanner actions, let's look at them all one by one:
- **terminal** ends the search and returns to the lexical analyzer the information about the terminal symbol that has just been read from the source text.  This information contains the terminal symbol code (some integer), the content of the piece of text read, the number of the source line, and the column in which the read piece of text is located. All possible actions that follow the terminal action are quietly ignored.
- **skip** discards the read piece of text and repeats the search. All possible actions that follow the terminal action are quietly ignored.
- **push** activates a new scanner. The name of the scanner we want to activate is located directly after the reserved word push. Its name must represent one of the defined scanners in the given .anglr file. Scanners are loaded onto a stack. The one that is on top of this stack is always executed by the lexical analyzer. This action should be followed by other scanner actions.
- **pop** removes the currently active scanner from the scanner stack. This activates the one that has been uncovered by this action. This action should be followed by other scanner actions.
- **event** this action should be used in those cases when the regular expression cannot be handled with the aforementioned actions. The reserved word event must be followed by the name of the event. In this case, the Anglr compiler will generate an event which will be performed by the scanner and is equipped with enough information so that the regular expression and the piece of text read by the scanner can be handled as needed. If the generated event is not implemented, the piece of text read by the scanner will be silently ignored and scanner will repeat the search. It is the programmer's duty to implement the event appropriately. All possible actions that follow the event action are quietly ignored.

❗Push and pop actions should be balanced. If they are not, it can lead to catastrophic consequences for the running program.

##### Lexer Part
So far, we have not said anything about attributes. At this point, it is necessary to be aware that some things in .anglr files are defined using attributes. The lexical analyzer is completely defined with the help of attributes, in our case:
```
[ UseScanner ScannerId='PeopleScan']
%lexer PeopleLexer
%{
%}
```
The following applies to the mentioned attribute:
- With the UseScanner attribute, we list all the scanners that the lexical analyzer will use.
- We list them by providing a named value list with names equal to UseScanner, whose values are the names of scanners.
- If the lexical analyzer is composed of multiple scanners, the list should contain a named value InitialScanner. Its value is the name of the scanner that the lexical analyzer will activate at the beginning of its execution.
- If the initial scanner is not listed in the list, the lexical analyzer will activate the first one in the list at the beginning of execution.

The definition of a lexical analyzer is composed in the usual way: to reserved word %lexer followed by lexer name (PeopleLexer in this case), followed by opening %{ and closing %}. In between is no regular content.

##### Parser Part
In this part, we define a grammar for our data, or for the language (in the grammatical sense) for all such data. Each such list is a sentence (again in the grammatical sense) in this language. For example: C# grammar (syntax rules) defines the C# language, and C# programs are sentences in the C# language. 

We can construct syntactic rules as we see fit. We can start with the smallest parts (from the bottom up) or first with the whole, which we break down into smaller parts (from the top down), we can also do it completely haphazardly, however it happens. Let's do it with the above approach. We will have these syntax rules:
- **list-of-personal-data** represents nonempty list of personal data of arbitrary length (length >= 1).
- **personal-data** represents single person
- **first-name** represents person's first name
- **last-name** represents person's last name
- **address** represents person's address

These syntactic rules can be written in the following way:
```
%parser PeopleParser
%{

list-of-personal-data
    :    personal-data
    |    list-of-personal-data personal-data
    ;

personal-data
    :    '{' first-name ',' second-name ',' address '}'
    ;

first-name
    :    text-info
    ;

last-name
    :    text-info
    ;

address
    :    text-info
    ;

%}
```

If we assemble all these parts, we get the contents of the .anglr file:
```
%declarations PeopleDcl
%{
    %terminal
    {
        left-brace    '{'
        right-brace   '}'
        comma         ','
        text-info
    }
    %regex
    {
        left-brace-RE    \{
        right-brace-RE   \}
        comma-RE         \,
        text-info-RE     \"([^"]|\"\")*\"
    }
%}

%scanner PeopleScan
%{
{left-brace-RE}
    terminal left-brace
{right-brace-RE}
    terminal right-brace
{comma-RE}
    terminal comma
{text-info-RE}
    terminal text-info
.
    skip
%}

[ UseScanner ScannerId='PeopleScan']
%lexer PeopleLexer
%{
%}

%parser PeopleParser
%{

list-of-personal-data
    :    personal-data
    |    list-of-personal-data personal-data
    ;

personal-data
    :    '{' first-name ',' second-name ',' address '}'
    ;

first-name
    :    text-info
    ;

last-name
    :    text-info
    ;

address
    :    text-info
    ;

%}

```
However, that is not all yet. It is necessary to arrange the things that are related to the generated source code:
- Each part of the .anglr file needs to be assigned a name of the C# class in which that part will be implemented.
- The individual parts must be interconnected so that they can exchange information with each other.

We do this with the help of attributes, similar to the C# language. This way we get the following .anglr file:
```
[ CompilationInfo ClassName='PeopleDeclarations' NameSpace='PeopleData' Access='public' TokenPrefix='token_' ]
%declarations PeopleDcl
%{
    %terminal
    {
        left-brace    '{'
        right-brace   '}'
        comma         ','
        text-info
    }
    %regex
    {
        left-brace-RE    \{
        right-brace-RE   \}
        comma-RE         \,
        text-info-RE     \"([^"]|\"\")*\"
    }
%}

[ Declarations Id='PeopleDcl' ]
[ CompilationInfo ClassName='PeopleScanner' NameSpace='PeopleData' Access='public' ]
%scanner PeopleScan
%{
{left-brace-RE}
    terminal left-brace
{right-brace-RE}
    terminal right-brace
{comma-RE}
    terminal comma
{text-info-RE}
    terminal text-info
.
    skip
%}

[ UseScanner ScannerId='PeopleScan']
%lexer PeopleLexer
%{
%}

[ Declarations Id='PeopleDcl' ]
[ Lexer Id='PeopleLexer' ]
[ CompilationInfo ClassName='PeopleParser' NameSpace='PeopleData' Access='public' ]
%parser PeopleParser
%{

list-of-personal-data
    :    personal-data
    |    list-of-personal-data personal-data
    ;

personal-data
    :    '{' first-name ',' second-name ',' address '}'
    ;

first-name
    :    text-info
    ;

last-name
    :    text-info
    ;

address
    :    text-info
    ;

%}

```

### Definition of Terminal Symbols and associated Regular Expressions

### Definition of Scanner

### Definition of Lexer

### Definition of Parser

## Building the Project
## Troubleshooting Setup
