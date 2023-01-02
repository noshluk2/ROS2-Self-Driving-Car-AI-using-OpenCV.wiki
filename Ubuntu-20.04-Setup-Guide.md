----

### **⚡ Using this Repository (Video)**
* Follow along with the video tutorial from the author to setup the project.
  * **[[How to Run the Project]](https://www.udemy.com/course/ros2-self-driving-car-with-deep-learning-and-computer-vision/learn/lecture/30013318#overview)**
----
### **⚡ Using this Repository (Steps)**

#### **1) Required Modules**
* Install the required modules using the terminal.
  * **[Python](https://github.com/noshluk2/ROS2-Self-Driving-Car-AI-using-OpenCV/blob/main/Repo_resources/installation_requirements_python.txt)**
  * **[ROS2](https://github.com/noshluk2/ROS2-Self-Driving-Car-AI-using-OpenCV/blob/main/Repo_resources/installation_requirements_ros.txt)**
#### **2) Setting Up Package**
* Clone the repository in you Home folder
```
git clone https://github.com/noshluk2/ROS2-Self-Driving-Car-AI-using-OpenCV.git
```
* Get into the downloaded repository
 ```
 cd path/to/ROS2-Self-Driving-Car-AI-using-OpenCV/
##e.g cd ~/ROS2-Self-Driving-Car-AI-using-OpenCV/
  ```

* Bring all models into your **.gazebo/models** ( requires gazebo to be installed )
 ```
 cp /models/* ~/.gazebo/models
 ```
 > Or manually copy->paste them into ~/.gazebo/models/ ( if not avaible press ctrl + H  , a hidden foler )

* Perform Colcon Build ( if not installed refer to Repo_resources/How_to_run_the_project.txt )
```
colcon build
```
* Source your Workspace in any terminal you open to Run files from this workspace ( Basic thing of ROS )
```
source /path/to/ROS2-Self-Driving-Car-AI-using-OpenCV/install/setup.bash
```
* (Optional for Power USERs ) Add source to this workspace into bash file
 ```
  echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
 ```
  > **NOTE:** This upper command is going to add the source file path into your ~/.bashrc file ( Only perform it once and you know what you are doing).This will save your time when running things from the Workspace


#### **3) Launching Project**
 ```
 ros2 launch self_driving_car_pkg world_gazebo.launch.py
 ```
   * Next terminal
 ```
 ros2 run self_driving_car_pkg computer_vision_node

 ```

#### **4) Launching Project (Satellite Navigation)**
 ```
 ros2 launch self_driving_car_pkg maze_solving_world.launch.py
 ```
   * Next terminal
 ```
 ros2 run self_driving_car_pkg sdc_V2

 ```