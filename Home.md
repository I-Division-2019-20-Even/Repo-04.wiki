
# NEED STATEMENT
Tony automation is an automation based company which is engaged in designing machines that balance a platform for various purposes like carrying objects from one place to another and holding mobile phones. It is now looking to expand it for other applications.
## INTRODUCTION
Basically, the self-balancing platform consists of a platform which is balanced by the movement of three motors in opposite direction to the movement of the platform. Arduino Mega process the tilt angles obtained from IMU and give instruction to the respective servo motors to rotate by certain angle depending on its previous position to balance or control the platform. IMU consists of ADXL345 Accelerometer and ITG3200 Gyroscope whose outputs are calibrated properly by using FILTER to give the precise angle. This angle is sent to PID or DCM algorithm which measures the error i.e. how far the current position of the platform is from the desired set point (balancing point). The algorithm attempts to minimize the error by adjusting the process control inputs. As of delving deep into vast knowledge pool of self-controlled and stabilized devices, the team felt to get firsthand knowledge of various control mechanisms, IMUs, filters, robust mechanical system. and At last, programming is done.

## How does balancing work:
The platform developed is able maintain accurate pitch and roll angles required for proper balancing of the platform. The platform balances the objects placed over it and hence prevent them falling from it in presence of mechanical disturbances.
## 1.What kind of information sources are to be searched.

[Self balancing platform](https://youtu.be/2kD8k4qUK1Y)
