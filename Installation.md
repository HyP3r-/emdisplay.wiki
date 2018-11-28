This project was developed for Ubuntu and Debian systems. But it can also run on other distributions.

# Automatic installation or update

Basically it is sufficient to run the install.sh script. This script should install all necessary programs and the project:

```
git clone https://github.com/HyP3r-/emdisplay.git
cd emdisplay
sudo install.sh
```

# Manual Installation

## 1. Install System Packages

The first step is to install the necessary software packages:

```
apt update
apt install python3 apache2
```

## 2. Install Project

Then clone the git repository and copy it to the appropriate directory. The permissions must also be adjusted.

```
git clone https://github.com/HyP3r-/emdisplay.git
sudo mkdir -p /opt
sudo cp -r emdisplay /opt
sudo chown -R root:root /opt/emdisplay
sudo chown -R www-data:www-data /opt/emdisplay/web
```

## 3. Create Virtual Environment

A virtual python environment must be created in the project directory. Furthermore, the stored requirements must be
installed.

```
cd /opt/emdisplay
python3 -m venv venv
source venv/bin/activate
pip install -U -r requirements.txt
```

## 4. Configure Django project

The Django project must be initialized and deployed.

```
source venv/bin/activate
cd /opt/emdisplay/web
python manage.py migrate
python manage.py collectstatic
```

## 5. Install Background Service

The system service is copied to the system directory, activated and started. 

```
cd /opt/emdisplay/service
cp emdisplay.service /etc/systemd/system
systemctl enable emdisplay.service
systemctl start emdisplay.service
```

## 6. Configure Apache

The next step is to configure the apache web server. The web server must execute the web server of the project with the
wsgi interface. The Python Runtime should be the virtual environment of the project.

## 7. Configure HylaFAX
