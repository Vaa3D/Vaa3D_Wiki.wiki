## Qt

- Download the latest qt online installer here(https://download.qt.io/archive/online_installers/)
- you will need to register a personal account and install Qt version 6.1 or above

- For the downloaded *qt-unified-linux-x64-4.2.0-online.run*, go to the download directory and execute

```shell
sudo chmod +x qt-unified-linux-x64-4.2.0-online.run
./qt-unified-linux-x64-4.2.0-online.run
```

- Then follow the instructions on the operating screen and wait for the installation
- The online installer will automatically install QtCreator



## Vaa3D Source Code

- Maybe you need to install git first

```shell
sudo apt-get install git
```

- Then clone the code from the Qt6_New branch

```shell
git clone -b QT6_NEW https://github.com/Vaa3D/v3d_external.git
```



## Preparing the operating environment

### OpenGL

```shell
sudo apt-get install build-essential
sudo apt-get install libgl1-mesa-dev
sudo apt-get install libglu1-mesa-dev
sudo apt-get install libglut-dev
```

If there is an error installing libglut-dev, execute

```shel
sudo apt-get install freeglut3-dev
```

### Some External Libraries

You may need to install SDL2

```shell
sudo apt-get install libsdl2-2.0
sudo apt-get install libsdl2-dev
```

HDF5

```shell
sudo apt-get install libhdf5-dev
```



## Vaa3D Compilation

- Use QtCreator to open **v3d_qt6.pro** in `~/v3d_main/v3d/`
- Configure 
- Just click the **Run** or **Build** button, the Vaa3D will run.

