## SUBSYSTEMS IDENTIFIED:

1)Self Balancing Unit

2)Motional Unit

3)User Acknowledgment Unit

|Type|Self Balancing Unit|Motional Unit|User Acknowledgment Unit|
|----|-------------------|-------------|------------------------|
|Material Interaction|0|1|1|
|Data Interaction|0|1|1|
|Spatial Interaction|0|1|0|

|Type|Motional Unit|Self Balancing Unit|User Acknowledgment Unit|
|----|-------------|-------------------|------------------------|
|Material Interaction|0|1|1|
|Data Interaction|0|1|1|
|Spatial Interaction|0|1|0|

|Type|User Acknowledgment Unit|Self Balancing Unit|Motional Unit|
|----|------------------------|-------------------|-------------|
|Material Interaction|0|1|1|
|Data Interaction|0|1|1|
|Spatial Interaction|0|0|0|

## Interface Performance Specifications:
|Self Balancing Unit|Motional Unit|User Acknowledgment Unit|
|-------------------|-------------|------------------------|
|Material Interaction|Motion and Balancing takes place by two wheels|IR Sensor is Placed at the Bottom such that it detects the Obstacle|
|Data Interaction|When the bot is in motion it should balance itself in the orientation|When the obstacle is detected the bot should stop and balance in that position|
|Spatial Interaction|Degrees of freedom is 2(one for linear motion and the other for rotational motion)|-----|

## Interface Performance Specifications:
|Motional Unit|Self Balancing Unit|User Acknowledgment Unit|
|-------------|-------------------|------------------------|
|Material Interaction|Motion and Balancing takes place by two wheels|IR Sensor is Placed at the Bottom such that it detects the Obstacle|
|Data Interaction|When the bot is in motion it should balance itself in the orientation|When the obstacle is detected the bot should stop|
|Spatial Interaction|Degrees of freedom is 2(one for linear motion and the other for rotational motion)|-----|

## Interface Performance Specifications:
|User Acknowledgment Unit|Self Balancing Unit|Motional Unit|
|------------------------|-------------------|-------------|
|Material Interaction|IR Sensor is Placed at the Bottom such that it detects the Obstacle|IR Sensor is Placed at the Bottom such that it detects the Obstacle|
|Data Interaction|When the obstacle is detected the bot should stop and balance in that position|When the obstacle is detected the bot should stop|
|Spatial Interaction|-----|-----|