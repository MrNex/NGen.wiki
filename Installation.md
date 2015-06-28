# Dependencies
Before installing and running the NGen you should make sure you have the following dependencies installed:

    [OpenGL](https://www.opengl.org/)

    [Freeglut](http://freeglut.sourceforge.net/)

    [GLEW](http://glew.sourceforge.net/)

Also, the NGen is compiled using [gcc](https://gcc.gnu.org/) & [make](https://www.gnu.org/software/make/), so you are going to want to have those installed as well! When dealing with Windows, I suggest using [MinGW](http://sourceforge.net/projects/mingw/). Anybody using MinGW, do note that MinGW does in fact come with OpenGL installed. 

# Linux

1. Clone the repository / download & unzip the zip file to the desired directory of installation
2. Open terminal and navigate to the directory of installation
3. Create a subdirectory Bin inside of the installation directory
4. Create a subdirectory State inside of the Bin directory
5. Type: 
      > make
6. You can now run the NGen's compiled simulation using ./NGen

# Windows

1. Clone the repository / download & unzip the zip file to the desired directory of installation
2. Run the WinInstall.bat file
3. Open a command prompt and run your make utility. If you are using MinGW:
        > mingw32-make
4. You can now run the NGen's compiled simulation by running the NGen.exe

