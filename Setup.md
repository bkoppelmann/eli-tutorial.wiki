# Downloading the Sources

You need git to download the ELI distribution by typing:
```
$ git clone https://git.code.sf.net/p/eli-project/eli eli-project-eli
```

# Compiling ELI
We highly recommend to create a local install folder e.g. ~/eli/install/
No navigate to the cloned 'eli-project-eli/' folder and run:
```
$ ./configure --prefix=/path/to/install/folder/
$ make -j4
```
During the build of ELI a ncurses window should appear. Don't worry, just follow its instructions. If it build successfully type:
```
$ make install
```
# Testing ELI
We highly recommend adding the ELI binary to you path via the bashrc
```
$ echo 'export PATH=$PATH:/path/to/install/folder/bin' >> .bashrc
```
or some setup script.
```  
$ echo 'export PATH=$PATH:/path/to/install/folder/bin' > setup-eli.sh
```
