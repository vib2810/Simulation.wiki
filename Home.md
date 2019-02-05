# PID Tuning of Mahindra-
## Basic Steps-
* Record the throttle vs car velocity response and convert the bag file into a .csv
* Open Matlab. Import this data by typing the command-
 <br> `   data=csvread("response.csv")`
* Now create 2 arrays, Input and Output by typing  <br>`   input=data[:,1]`
<br>`   output=data[:,2]`
* Open the PID Tuner App in Matlab. In the Plant Identification tab(top left) clock on Idenfify Plant from Input and Output data(last option)
* Now while importing the data, you need to provide it with the input and output arrays that we just created, and the iteration time of the controller(ours in 10ms)
* Now there are many options available(Single Pole, Double Pole, State Space Model etc). Choose the one you think will fit best(usually state space of order 2 works)
* Experiment with the options till you obtain the required plant you desire. You can add integrator, delay and other pre processing to your input too.
* Now save your plant model. In the PID tuning section you can now experiment with the Robustness and Rise Times of the PID controller to obtain the required gain values
* Now you can export the controller and the plant model in the matlab workspace if you want to run other simulations, or just for future reference

# Getting the data from Gazebo-
* Run the gazebo simulator with prius car in it
* Add the ground plane and delete all surroundings
* Run the code pid_tuner.cpp to give your desired throttle input. This node records 
everything in the topic /info. Record this topic using rosbag record command   
`rosbag record -O subset --chunksize=1024 /info`
* Now convert this .csv
* To the test the tuned values, Run the code pid_test.cpp by 
` rosrun pid_tuner pid_test`

# Example data files-
Inside the _/pid_tuner_ folder, there is a _Mahindra_1r.csv_ file. It contains sample input and output response of the Mahindra Car which Can be used with MATLAB to try out the PID Tuner App
