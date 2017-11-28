
Suivre les mêmes étapes de [Installation](https://github.com/pja35/SXP/wiki/Installation)
...Sauf pour l'installation de la GUI il faut: 

## Windows 

remplacer la ligne :

``"electron-packager . SXP --platform=windows --arch=x64 –version=1.2.3"`` par :

``"electron-packager . SXP --platform=win32 --arch=x64 --electron-version=1.2.3"``

## Linux 

remplacer la ligne : 

``"electron-packager . SXP --platform=linux--arch=x64 –version=1.2.3"`` par :

``"electron-packager . SXP --platform=linux --arch=x64 --electron-version=1.2.3"``