# SMS Automocation Tool Service

SMS-ATS is an project built using **Laravel 12**

---

## Backend
- Laravel 12 Framework + Filament 4.0  
- PHP 8.2  

## Database
- MySQL  

---

## Local Project Setup

### 1. Install WSL2
[Microsoft WSL2 Installation Guide](https://learn.microsoft.com/en-us/windows/wsl/install-manual)

### 2. Install a Linux Distribution
Download Ubuntu from the Microsoft Store (recommended).

### 3. Run Ubuntu
Run **Ubuntu 24.04.1+** inside WSL.

### 4. Configure Package Repositories
**4.1 Update package index**
```bash
sudo apt update
```

**4.2 Install prerequisites for adding PPAs**
```bash
sudo apt install -y software-properties-common ca-certificates lsb-release apt-transport-https
```

**4.3 Add the PHP PPA repository**
```bash
sudo add-apt-repository ppa:ondrej/php -y
```

**4.24 Update again to load new packages**
```bash
sudo apt update
```

### 5. Download and Install PHP : 

**5.1 Choose the PHP version PHP 8.2 as**
```bash
sudo apt install php8.2-cli
```
**5.2 Verify PHP Installation**
```bash
php --version
```

### 6. Install Docker Compose in WSL:
```bash
sudo apt install docker-compose
```
### Download and Install Composer:
**7.1 Run the following commands in your WSL terminal to download and install Composer:**
```bash 
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
```
```bash 
php composer-setup.php
```
```bash 
php -r "unlink('composer-setup.php');"
```

**7.2 Move Composer to a Global Location:**
```bash 
sudo mv composer.phar /usr/local/bin/composer
```
**7.3 Verify Installation:**
```bash 
 composer --version
```

## HOW TO RUN THE PROJECT

Clone the Repo inside the wsl - (FOR CDS)
- git clone https://gitlab.carespanasia.com/csph/carespan-epo-service.git

### incase of missing extensions for php 8.2
### Install the missing PHP 8.2 extensions:

```bash 
sudo apt install -y \
  php8.2-xml \
  php8.2-intl \
  php8.2-gd \
  php8.2-curl
```
```bash 
sudo apt install -y php8.2-zip
```
```bash
sudo apt-get install php8.2-mbstring
```
```bash 
composer install 
```

### open the project folder ###
 - code .
 - update .env file configuration (FOR CDS)

open docker desktop

✅ 1. Enable WSL Integration in Docker Desktop
Open Docker Desktop on your Windows machine.
Go to Settings → Resources → WSL Integration.
Enable integration for your Ubuntu-20.04 distribution.
Click Apply & Restart.

run the project

```bash
 - source .bashrc
 - sail up
 - sail artisan key:generate
 - sail artisan storage:link (link storage for Files)
 - sail artisan migrate (Run Migration)
 - sail artisan db:seed (Run Seeders)
 ```

```bash 

URL :  http://localhost

Admin Login URL : http://localhost/app/login
Default User : admin@admin.ph
             : admin1234
```

