***Установка на Ubuntu 15.10***  
1. установите необходимые зависимости:  
`sudo apt-get install vagrant git virtualbox`  
2. добавьте `192.168.13.37  giger.local` в файл хостов:  
`sudo -- sh -c "echo  \ \ >> /etc/hosts";sudo -- sh -c "echo 192.168.13.37  giger.local >> /etc/hosts"`  
3. создайте в вашей домашней директории папку проекта и перейдите в нее:  
`mkdir ~/giger.local &&  cd ~/giger.local`  
4. клонируйте репозиторий проекта Гигер (точка в конце команды важна!):  
`git clone https://github.com/Teplitsa/giger.git .`  
5. запустите Vagrant командой  
`vagrant up`

***Установка на OS X***  
1. Установите Vagrant  
http://www.vagrantup.com/downloads  
2. добавьте `192.168.13.37  giger.local` в файл хостов:  
`sudo -- sh -c "echo  \ \ >> /etc/hosts";sudo -- sh -c "echo 192.168.13.37  giger.local >> /etc/hosts"`  
3. создайте в вашей домашней директории папку проекта и перейдите в нее:  
`mkdir ~/giger.local &&  cd ~/giger.local`  
4. клонируйте репозиторий проекта Гигер (точка в конце команды важна!):  
`git clone https://github.com/Teplitsa/giger.git .`  
5. запустите Vagrant командой  
`vagrant up`

***Установка на Windows***  
1. Установите:  
--Vagrant http://www.vagrantup.com/downloads  
--GIT для Windows http://git-scm.com/download/win  
--виртуализатор VirtualBox https://www.virtualbox.org/wiki/Downloads  
2. добавьте `192.168.13.37  giger.local` в файл локальных хостов   
`%SystemRoot%\system32\drivers\etc\hosts `  
3. создайте в вашей домашней директории папку проекта и перейдите в нее:  
`mkdir ~/giger.local`
`cd ~/giger.local`  
4. клонируйте репозиторий проекта Гигер (точка в конце команды важна!):  
`git clone https://github.com/Teplitsa/giger.git .`  
5. запустите Vagrant командой  
`vagrant up`  
Eсли запуск не сработал, возможно дело в наличии кириллицы в имени системного пользователя, т.к. домашняя папка _vagrant_ по умолчанию располагается в ней. Исправить это можно создав папку для _vagrant_ (например: `E:\vagrant`) и установив ее как домашнюю папку _vagrant_, выполнить команду `set VAGRANT_HOME=E:\vagrant`.