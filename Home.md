Welcome to the AnglrLanguageServer-VS2022 wiki!

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/miranvodnik/AnglrLanguageServer-VS2022)

# Overview
## What Is Anglr
Anglr is a language‑processing and code‑generation toolchain designed for developers who want to build parsers, semantic models, and code generators in .NET environment. It combines a powerful grammar language with a robust MSBuild integration, enabling seamless parsing and code generation during the build process.
## Key Features
- **Anglr Language** is used to create **Context Free Grammar (CFG)** syntactic rules with which we describe the structure of the text we want to analyze. These syntax rules are very similar to syntax rules specified with other language-processing tools like yacc, Bison, Antlr, etc. Essentially, it is an upgrade of EBNF, with some rules added, which make EBNF code more compact and readable.
- **Anglr Compiler** is a tool with which we compile syntactic rules. It can be run independently in the **command line** or integrated into **Visual Studio**. If syntax rules compiled correctly, Anglr Compiler generates a set of C# files that can be used for developing another compiler, namely the one that understands compiled syntactic rules.
- **MSBuild integration** for automatic processing of grammar files and generated code in Visual Studio projects and solutions. Files that contain syntax rules are compiled automatically by integrated Anglr Compiler. In the same way, all generated C# files are also compiled automatically.
- **Editor Features** 
- **Debugging Features** allow monitoring the operation of the parser of the generated compiler in real time.
## Why Anglr
Anglr integrates directly into .NET, making grammars and generated code part of normal development workflow.
