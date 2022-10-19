<ins>__Requirements__</ins><br>
This page will walk you through the steps required to set up the project to work with Linux.<br>
The project is mainly tested on Arch Linux with G++ 12.2.0, Make 4.3 and findutils 4.9.0.<br>
If you're using VS Code you'd also need gdb 12.1 as well as the official Microsoft C/C++ extension.<br>
Other versions of the specified tools may work but are not tested.<br>
The C++ version used is C++17 and same goes for C if used, which runs on C17.<br>
These two runs specifically under gnu++17 and gnu17.

<ins>__Preface__</ins><br>
The first section will go through the cloning and basic setup of the repository.<br>
The second section will assume you're not using VS Code for running and debugging the code,<br>
while the third section will assume you do.<br>
If anything else is missing from here, feel free to create a pull request addressing it, and I will take a look.<br>
However, most problems could be solved with some common sense.

## Project Clone and Setup

<ins>__1. Fork the repo__</ins>

This is completely optional, but if you plan on making a pull request this is definitely a must do. For most people who simply use the program though, move to step 2.

<ins>__2. Clone the repo__</ins>

Open a terminal and run `git clone --recursive https://github.com/Kirdow/Dern`. There is currently no submodules in use but it's always a good idea to include `--recursive` just in case.<br>
Also remember if you forked the repo, you need to replace `Kirdow/Dern` with `YourName/Dern` and replace `YourName` with whatever your name is, or wherever you forked it to.

## Working without VS Code

If you're working without VS Code, there's a set of 7 bash files in use:
* `./build.sh` __-__ Runs the Makefile to build the code, as well as setting the required variables for the script to work correctly.
* `./run.sh` __-__ Runs the built binary.
* `./clean.sh` __-__ Cleans the project from object files and the pre-compiled header.
* `./dclean.sh` __-__ Cleans the built binary file.
* `./fclean.sh` __-__ File for running both `./clean.sh` and `./dclean.sh` at once.
* `./exec.sh` __-__ Runs `./fclean.sh`, `./build.sh` and `./run.sh` in that order.
* `./execl.sh` __-__ Runs `./exec.sh` on a loop waiting for key press after each iteration (cancel with Ctrl+C). Also applies the default `test.dern` Dern file which contains test code for the latest feature worked on as of the current commit.

The script used when actively developing the project is `./execl.sh`, although you'll probably just use `./build.sh` and `./run.sh`.<br>
If changes occur, make sure to also run `./fclean.sh` in order to do a fresh build.<br>
Take note when using `./run.sh` that you do need to specify the file, for example `test.dern` which is provided by default, you'd want to run the command as `./run.sh test.dern`. Same goes for `./exec.sh`, you'd want to run `./exec.sh test.dern` if you want to rebuild and run with `test.dern`.

*Always check the bash files before running them as I can't make sure they always do what I've told you they do. Never ever run files that you don't know what they're doing.*

## Working with VS Code
If you're working with VS Code, you do need `gdb` installed as well as the [Microsoft C/C++ VSCode Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools).<br>
Currently there's 2 launch configurations.

__1\) Run DernApp__
- This runs the app normally assuming it's already build

__2\) Build & Run DernApp__
- This builds and runs the app

Both of these will specify `test.dern` which is included by default, as also mentioned in the previous section.