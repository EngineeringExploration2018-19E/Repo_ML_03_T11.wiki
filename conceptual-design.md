### Task 2.1: For the chosen need statement, write the problem definition 

“Design an attractive, stable and automated missile launching device. It should be all terrain movable and should be able to launch multiple missiles at a time. User should be able to set the target and launch the missile. The missiles should
be automatically reloaded. The minimum range of the projectile should be 4 feet and the device should be capable of storing 5-6 missiles. Cost of the missile launcher should not exceed 4k and weight should not exceed 3kg.  The resource energy should last at least for 3 hours. The launcher should be 180 degree rotatable. It should be rugged and user_friendly.”

### Task 2.2: Write Use case diagram to represent the above system.
![capture](https://user-images.githubusercontent.com/42520163/45890903-bebabb00-bde1-11e8-9268-a0c613ae39b4.PNG)

### Task 2.3: Functional Structure (Write detailed system sub functions for each Usecase)
|**Use case**|**Sub functions list**|
|----------------------|---------------------------------------|
|**1.Starting a device**|Actuate electricity
|                     |  Supply power|
 |                     | Process data |
 |                     | Starts all the subsystems|
|**2.Controlling the movement**|Process data|
||Connects the circuits |
||Executes the movement|
|**3.Loading missiles**|Storing the missiles in the main storage
|   |Loading 4 missiles into the magazine|
|**4.Setting the target**|Process data|
||Locating the target according to data|
||Aiming at the target| 
|**5.Command to launch**|Process data to launch|
||Loading the missile chamber |
||Launching the missile |
### Task 2.4: List the inputs, outputs of the system and represent black box model 

|**Inputs**|**Outputs**|
|----------------------|---------------------------------------|
|1. Energy resource|1.Energy resource|
|2. Material |2. Material |
|3. Data||

![capture1](https://user-images.githubusercontent.com/42520163/45892278-46ee8f80-bde5-11e8-940c-ac2016896c38.PNG)

###  2.5: Write the glass box representation of the above system

![capture2](https://user-images.githubusercontent.com/42520163/45893555-3fc98080-bde9-11e8-8994-db7f50b873db.PNG)


### Task 2.6: Complete the morphological chart by exploring the other alternative means of achieving the sub functions. (You are allowed to use internet to explore means)

|**Function**|**Mean1**|**Mean2**|**Mean3**|**Mean4**|
|-----|----|----|---|----|
|Actuate electricity|Dry cell|Lithium ion polymer battery|Aluminium-ion battery|Nickel–zinc battery|
|Supply power|copper wire|aluminium wire|twisted pair|Coaxial Cable|
|Process data|Aurdino||||
|Starts all the subsystems|12v battery|9v battery|||
|Connects the circuits|breadboard|5v relay|||
|Motor starts rotating|stepper motor|servo motor|DC motor|dial motor|
|Executes the movement|capillary rubber track|rubber wheels|metallic wheels||
|Storing the missiles in the main storage|plastic container ||||
|Loading 4 missiles into the magazine|rotating fan|piston |pressure|spring|
|Locating the target according|laser|gps|||
|Aiming at the target|joystick|Bluetooth|||
|Launching the missile|roller mechanism|spring mechanism|||

## Task 2.7: In the above table draw the selection path showing the concepts draw the four conceptual models below.
### Concept 1

![concept 1](https://user-images.githubusercontent.com/42520163/46057909-c4aff380-c175-11e8-84c4-c82b3af8bf78.jpg)

### Concept 2

![concept 2](https://user-images.githubusercontent.com/42520163/46057914-d0031f00-c175-11e8-8227-271d4759d6c4.jpg)

### Concept 3

![concept 3](https://user-images.githubusercontent.com/42520163/46058043-8535d700-c176-11e8-8e7d-3ec7850f4e5a.jpg)

### Concept 4

![concept 4](https://user-images.githubusercontent.com/42520163/46058037-7b13d880-c176-11e8-90c5-ae7eaf698206.jpg)

## Below are the identified and prioritized objectives
1. User friendly
2. Cost
3. All terrain movable
4. Use of standard parts
5. 180 degree rotation

## Assign weightage for the stated objectives

|**Objectives**|**Weightage**|
|-----|-----|
|**User friendly**|6|
|**Cost**|5|
|**All terrain movable**|8|
|**Use of standard parts**|7|
|**180 degree rotation**|9|

## PUGH Chart
|**Objectives**|**Design Idea 1**|**Design Idea 2**|**Design Idea 3**|**Design Idea 4**|
|---------|---------|--------|---------|-------|
|**User friendly**|++|+|DATUM|+|
|**Cost**|+|-|DATUM|-|
|**All terrain movable**|++|++|DATUM|--|
|**Use of standard parts**|+|+|DATUM|-|
|**180 degree rotation**|++|++|DATUM|++|   
|**+ Score**|58|47|0|24|
|**- Score**|0|5|0|28|
|**Total**|58|42|0|-4|


The Best concept selected is **Design Idea 1**

## Justification
|**Design Idea no**|**Objectives**|**Score given**|**Justification**|
|---|----|----|---|
||**User friendly**|+12|it is more user-friendly as it has only one motor to control|
||**Cost**|-5|it cost high as it has standard parts such as capillary track|
|1.|**All terrain movable**|+16|it has capillary track which helps to move in all terrain|
||**Use of standard parts**|+7|standard parts such as spring, capillary track is used|
||**180 degree rotation**|+18|it is featured with clockwise and anticlockwise rotation of the launcher|
|||||
||**User friendly**|+6|it is less user-friendly as it has only one motor to control|
||**Cost**|-5|it cost high as it has standard parts such as servo motor|
|2.|**All terrain movable**|+16|it has capillary track which helps to move in all terrain|
||**Use of standard parts**|+7|standard parts such as servo motor is used|
||**180 degree rotation**|+18|it is featured with clockwise and anticlockwise rotation of the launcher|
|||||
||**User friendly**|0|-|
||**Cost**|0|-|
|3.|**All terrain movable**|0|-|
||**Use of standard parts**|0|-|
||**180 degree rotation**|0|-|
|||||
||**User friendly**|+6|it is less user-friendly as it has only one motor to control|
||**Cost**|-5|it cost high as it has standard parts such as servo motor|
|4.|**All terrain movable**|-16|it has wheels which is not all terrain|
||**Use of standard parts**|-7|it does not use standard parts|
||**180 degree rotation**|+18|it is featured with clockwise and anticlockwise rotation of the launcher|
