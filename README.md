# Dragon

Dragon is Chimera's game client launcher. This open-source version of the project excludes the auto-patch / launcher application, but includes the command-line code injector and three modules: a flash module that loads the ActiveX Flash plugin from the client's directory, a connect module for redirecting socket connections for private servers, and a websites module for redirecting / blocking website popups. 

Dragon uses code injection to change the behavior of the game client. It starts a new process for the game client in a suspended state. Then, queues asynchronous procedure calls on the main thread of the client using QueueUserAPC. Once injected, the process is resumed. Modules injected into the client will load before the entry point of the client is called.

## Getting Started

To compile and run Dragon from source, 

1. Download and install VC++22 using the Visual Studio 2022 installer.
2. In Dragon.Launch's project Debugging properties, find Command Arguments.
3. Set arguments for the client path, exe, and blacknull. Example: "G:\Conquer\5615" Conquer.exe blacknull.
4. Ensure the project is being built in the x86 configuration (Conquer Online is 32-bit).
5. Build and run the project.

## FAQs

* __Q: Why is Conquer.Loader.exe showing up as a virus in my anti-virus?__<br />
A: It uses code injection to load modules into the client. You can add this executable to your exclusions list.
* __Q: What is blacknull?__<br />
A: Blacknull is a command-line argument to the game client for bypassing the official auto-patch requirement.
