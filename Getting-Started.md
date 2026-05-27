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
## First Anglr File
## Building the Project
## Troubleshooting Setup
