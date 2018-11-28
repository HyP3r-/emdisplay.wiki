This page describes the structure of the system. Basically this project is based on the original project of windele. This project consists of two components: the web interface and the background service.

# Background Service

The background service monitors at regular intervals whether a new fax has been received in the `/var/spool/hylafax/recvq` folder. If a new fax exists, it is read from the folder and stored in the database. The background service uses the Django ORM of the web interface.

In the next step the fax is read using tesseract or cuneiform (OCR). The relevant information (street, house number, city, vehicles used) is extracted using a set of regular expressions (template). The information obtained is also stored in the database.

The information obtained is merged with a mail and sms template and sent.

# Web Page

The web interface consists of two areas: the status page which for example can be displayed in the hall of the fire brigade building and the configuration page.

## Status Page

If there is no fire brigade mission, the status page displays the current time, the status of the vehicles and current messages.

If there is a fire brigade mission, all data obtained from the fax will be displayed. The image is divided into several areas: Route to the location, details of the location, exact location description and alarmed vehicles.

Both sites can be customized with templates.

## Configuration Page

The configuration page is used to adjust the individual points of the system. For example, the templates for the website, mail and SMS can be adapted. The mail and SMS recipients can be stored and existing emergency vehicles can be adjusted.