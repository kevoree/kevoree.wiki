udev rule to get access on Arduino ATmel Duamilanove on linux:

SUBSYSTEMS=="usb", ATTRS{product}=="FT232R USB UART", ATTRS{idProduct}=="6001", ATTRS{idVendor}=="0403", SYMLINK+="arduino arduino_$attr{serial}"

you need to had this rule in a file called /etc/udev/rules.d/09-arduino.rules
then your board is available on /dev/arduino