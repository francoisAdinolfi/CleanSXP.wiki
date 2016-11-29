# Install for Ubuntu 16.04 LTS

## Install git

    sudo apt-get install git  
    mkdir git  
    git config --global user.name “alice”  
    git config --global user.email alice@mail.com  
    git config --global core.editor gedit  
    git config --global merge.tool kdiff3  
    git config --global credential.helper cache  
    git config --global push.default simple  
    git config --list  

## Clone CleanSXP

    git clone https://github.com/francoisAdinolfi/CleanSXP.git

## Install compiler tools

    sudo apt-get install default-jdk  
    sudo apt-get install nodejs-legacy   
    sudo apt-get install nodejs-npm  
    sudo apt-get install gradle  
    sudo npm install electron-packager -g

## Install Backend

    cd ~/git/SXP  
    gradle build

## Launch GUI

    cd src/main/js/
    google-chrome --disable-web-security --user-data-dir html/index.html

## Launch Backend

    gradle run