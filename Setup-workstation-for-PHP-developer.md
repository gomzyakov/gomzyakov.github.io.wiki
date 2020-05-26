### Ubuntu 20.04

- Скачиваем iso-образ Ubuntu (https://ubuntu.com/download/desktop);
- С помощью стандартной программы `Disks` создаем загрузочную флешку;

### Chrome

- Download Chrome from here https://www.google.com/intl/en_us/chrome/
- Install by `Ubuntu Software` app (just duuble-click)

### Dropbox

https://www.dropbox.com/install-linux

### KeePassXC

```
sudo apt install keepassxc
```

### From Ubuntu Software

- VLC
- Skype
- Transmission
- VS Code

### Setup VS Code

- Install extension https://marketplace.visualstudio.com/items?itemName=Shan.code-settings-sync
- Get to extension link to gist like a https://gist.github.com/gomzyakov/589640afad0f4d784ab65c8592f8908a

### Telegram

```sh
sudo snap install telegram-desktop
```

### Switch language by Caps Lock

Open up terminal and enter:

```sh
sudo add-apt-repository universe
sudo apt install gnome-tweak-tool
```

In Tweaks:

- Keyboard & Mouse
- Additional Layout Option
- Switch to another layout
- Check `Caps Lock`

### The screen is always on

- Run `Settings` app
- Select `Power` menu
  - Set `Blank Screen` as `Never`
  - Set `Automatic Suspent` to `Off`

### Git

```sh
sudo apt install git
git -v
```

### PHP

```sh
sudo apt install php7.4-cli
```

После редактирования ___
```
sudo apt-get install php-mbstring
sudo apt install php-xml
```

### Composer

```sh
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === 'e0012edf3e80b6978849f5eff0d4b4e4c79ff1609dd1e613307e16318854d24ae64f26d17af3ef0bf7cfb710ca74755a') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
sudo mv composer.phar /usr/local/bin/composer
php -r "unlink('composer-setup.php');"
```

### Oh my ZSH

```sh
sudo apt install zsh
zsh --version
chsh -s $(which zsh)
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

Change theme to agnoster (line `ZSH_THEME`)

```
sudo apt-get install fonts-powerline
```

```
nano ~/.zshrc
```

And set:

```
USER=``
```

### Docker

Считаем, что пользователь имеет логин `gomzyakov`:

```
curl -fsSL get.docker.com | sudo sh
sudo usermod -aG docker gomzyakov
```

Инструкция по установке `docker-compose`: https://docs.docker.com/compose/install/#install-compose

### PhpStorm

Download Toolbox from https://www.jetbrains.com/toolbox-app/

### FileZilla

```sh
sudo apt install filezilla
```

### Syblime text


### Install Node.js and npm
We’re going to use Node Version Manager (nvm) to install Node.js and npm.

curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.1/install.sh | bash
Open the ~/.bash_profile file, and make sure source ~/.bashrc is written in there somewhere. Restart the terminal.

Run the install command.

nvm install node
Run the use command.

nvm use node
Now using node v8.2.0 (npm v5.3.0)
Now that Node.js and npm are installed, test them by typing node -v and npm -v.

### Postman

```
snap install postman
```