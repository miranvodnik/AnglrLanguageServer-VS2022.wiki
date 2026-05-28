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
We write the contents of Anglr files (files with the `.anglr` extension) in accordance with special rules. The list of all these rules is called the **Anglr Grammar**. With these rules (basically with Anglr Grammar itself) we can define any **Context Free Grammar (CFG)**, like generally known grammars, such as C# grammar, Java grammar, or grammars that are known only to a narrow circle of people and are defined in order to analyze the structure of some data that is within their domain of operation.

In this chapter we will learn only a few of these rules, but enough so that we can put together a simple example.

Anglr is a so-called compiler-compiler. This means that we want to implement a new compiler with its help. Anglr allows us to define syntactic and lexical rules for the grammar of a new compiler. In this case, we will define a grammar for arithmetic expressions that allows addition, subtraction, multiplication, and division of integers. The language defined by this grammar represents the set of all possible aforementioned arithmetic expressions. Anywhere in these expressions, comments may also appear, but they are not part of the language and must be removed by the compiler.

In this example we will show you how to define grammar for arithmetic expressions that allows addition, subtraction, multiplication, and division of integers.
The workflow is as follows:
- First, we define the things that make up arithmetic expressions: operators, integers, and parentheses. We call these things terminal symbols. These are the symbols that actually appear in the source text.
- then we define regular expressions that represent the content of terminal symbols
- Next, we define scanners. These are objects that know how to extract terminal symbols from source text. There can be multiple scanners, but in our case we will define only one.
- Then we need to define the lexical analyzer. We define it by specifying which scanners make it up. In our case, there is only one.
- Finally, we define the grammar (syntax rules) for our set of arithmetic expressions.
### Definition of Terminal Symbols and associated Regular Expressions

### Definition of Scanner

### Definition of Lexer

### Definition of Parser

## Building the Project
## Troubleshooting Setup
