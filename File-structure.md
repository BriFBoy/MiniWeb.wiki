# The File structure
The file structure is structured into different directories. The most important directories are /app and maybe /bin if you want to run the program. /app is where all the files for the website is going to live and MiniWeb is useing a enviroment variable to get where the /app directory is. This means you can change where the website files live.
```
└── MiniWeb/
    ├── Include/ # The c header files
    ├── app/     # Files for your website
    ├── bin/     # The outputted binary file
    ├── obj/     # Temp object files
    ├── src/     # Server source code
    ├── README.md
    ├── dockerfile
    └── makefile
```
## Non-Important directories
The rest of the directories are not going to be something you will need to think about, but if you want to edit the source code this is what you need to know. The /Include and /src is where the source code lives and it is where all the logic happens. There are going to be diffrent files there that have a different job, like the ```httpbuilder.c``` and the ```pars.c``` file. In /Include the header files for the said c files live. There are called the the same other then the .h at the end. There are some file that does not have a .c equivalent like the ```global.h```. The ```global.h``` have stuff that will be the same no matter where you are. This is code like status codes and the default MAXBUFFSIZE.

