### Product architecture

## Step 1. Creatin of function structure

![capture3](https://user-images.githubusercontent.com/42520163/45900592-d869fb80-bdfd-11e8-8ae2-39646ae954c0.PNG)

## Step 2. Clustering of associated functions and sub functions into module chunks 

![cluss](https://user-images.githubusercontent.com/42520163/45912930-4edf1b80-be47-11e8-9431-0482000f9a9b.PNG)

subsystem1: **starting the device**
            1.process data
            2.start all the subsystems
            3.connects the circuit
            4.motor starts rotating
subsystem2: **controlling the movement** 
            1.process data
            2.executes the movement
subsystem3: **Loading missiles**
            1.Storing the missiles in the main storage
            2.Loading 4 missiles into the magazine
            3.Loading the missile chamber 
subsystem4: **setting the target**
            1.process data
            2.Locating the target according to data
            3.Aiming at the target
subsystem5: **Command to launch**
            1.Process data to launch
            2.Launching the missile
