## Back End / Front End Separation
We have separated the WebGUI from the python backend scripts as much as possible. This is so each can operate independently in the case of bugs, simpler development and the ability to use them as separate services.
The back end scripts currently serve live information to a basic python web server in the form of .json. Information is easily retrieved by http-get. Logging and historical information is currently saved to a sqlite database.

### Front end
Currently a django platform with leaflet mapping. Using a web UI to be cross platform, remote access and to exploit the extensive amount of javascript libraries out there.

### Back end
All python, retrieving positioning from a serial gps interface (usb gps is still emulated as a serial interface). Many more data input devices to be added in the future such as multiple gps receivers, sensors, iso bus, cameras for vision system, radar or anything that is required.