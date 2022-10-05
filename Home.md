Welcome to the Dern wiki!

### What is Dern?
Dern is a Programming/Scripting Language developed by me as an experiment and mission to fulfill what I didn't finish in 2013. It's made fully in C++ and uses a Tokenizer-Lexer system as a base. Everything is custom written by me as a way to learn C++ and creating a programming language on my own has been one of my long term goals since I started. As I don't look at real language architecture when creating this, don't expect any huge performance gains compared to other languages. This is a project made for fun, and nothing more.

*For more information, check [the About page](https://github.com/Kirdow/Dern/wiki/About).*

## Installation
At the current point in time, I have no release cycle set up. The only way to get a copy is to clone the repository and build the code from there.

## Project clone and setup
This project uses C++17 with G++, and uses Makefile as the build script. It's also running primarily under Arch Linux with bash, so Windows an macOS is not officially supported, but may still work.

<ins>__1. Clone the repo__</ins>

Open a terminal an run `git clone --recursive https://github.com/Kirdow/Dern`. There is currently no submodules in use but it's always a good idea to include `--recursive` just in case.

<ins>__2. Bash files__</ins>

There's currently a set of 7 bash files in use for this project:
* `./build.sh` __-__ Runs the Makefile to build the code, as well as setting the required variables for the script to work correctly.
* `./run.sh` __-__ Runs the built binary.
* `./clean.sh` __-__ Cleans the project from object files and the pre-compiled header.
* `./dclean.sh` __-__ Cleans the built binary file.
* `./fclean.sh` __-__ File for running both `./clean.sh` and `./dclean.sh` at once.
* `./exec.sh` __-__ Runs `./fclean.sh`, `./build.sh` and `./run.sh` in that order.
* `./execl.sh` __-__ Runs `./exec.sh` on a loop waiting for key press after each iteration (cancel with Ctrl+C). Also supplies the default `test.dern` Dern file which contains test code for the latest feature worked on as of the current commit.

The script used when actively developing the project is `./execl.sh`, although you'll probably just use `./build.sh` and `./run.sh`.<br>
If changes occur, make sure to also run `./fclean.sh` in order to do a fresh build.<br>
Take note when using `./run.sh` that you do need to specify a file, for example `test.dern` which is provided by default, you'd want to run the command as `./run.sh test.dern`.

*Always check the bash files before running them as I can't make sure they always do what I've told you they do. Never ever run files that you don't know what they're doing.*

## Tools and Libraries
Dern primarily uses these for active development:

### **Software/Tools**
- [<img src="https://code.visualstudio.com/assets/images/code-stable.png" alt="Code" width="16" height="16"> Visual Studio Code](https://code.visualstudio.com/ "Visual Studio Code Website") as primary editor/IDE
- [<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Kirdow/Dern/master/images/heckert-dark.png"><img src="https://raw.githubusercontent.com/Kirdow/Dern/master/images/heckert-light.png" alt="GNU" width="16" height="16"></picture> G++](https://gcc.gnu.org/ "GNU GCC Website") as compiler/linker
- [<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Kirdow/Dern/master/images/heckert-dark.png"><img src="https://raw.githubusercontent.com/Kirdow/Dern/master/images/heckert-light.png" alt="GNU" width="16" height="16"></picture> Make](https://www.gnu.org/software/make/ "GNU Make Website") as build script
- [<img src="https://en.cppreference.com/favicon.ico" alt="C++" width="16" height="16"> C++17](https://en.cppreference.com/w/cpp/17 "C++17 @ cppreference.com")

### **System**
- [<img src="https://archlinux.org/static/logos/archlinux-logo-light-scalable.1ae4cc2e2469.svg" alt="Arch Linux" height="20">](https://archlinux.org/) as Operating System
- [<img src="https://raw.githubusercontent.com/qtile/qtile/master/logo.png" alt = "Qtile" height="20">](http://www.qtile.org/) as Window Manager
