# Downloading the Sources

You need git to download the ELI distribution by typing:
```
$ git clone https://git.code.sf.net/p/eli-project/eli eli-project-eli
```

# Compiling ELI
We highly recommend to create a local install folder e.g. `~/eli/install/`. Navigate to the cloned 'eli-project-eli/' folder and run:
```
$ ./configure --prefix=/path/to/install/folder/
$ make -j4
```
During the build of ELI a ncurses window should appear. Don't worry, just follow its instructions. Once it  has been build successfully, type:
```
$ make install
```
# Testing ELI
We highly recommend adding the ELI binary to your path via the bashrc:
```
$ echo 'export PATH=$PATH:/path/to/install/folder/bin' >> .bashrc
```
or some setup script:
```  
$ echo 'export PATH=$PATH:/path/to/install/folder/bin' > setup-eli.sh
```
Now you can either start a new terminal or source setup-eli.sh. Once it is on you path you can test it by typing: 
```
$ eli
```
which should invoke the ELI shell:
```
Eli Version 4.8.1 (? for help, ^D to exit)
-> 
```
You can quit it by pressing CTRL-D