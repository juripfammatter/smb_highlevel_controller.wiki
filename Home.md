# SmbHighlevelController

## public
>`SmbHighlevelController(ros::NodeHandle& nodeHandle)`<br> Constructor

## private
>`bool readParameters(void)`<br> Reads parameters from config.yaml file and safes them in local variables

>`float limit(const float value, const float limit)` <br> Saturation-function

>`float getGain(const float angle, const std::string &dof)`<br> Calculate gain depending on "linear" or "angular" flag

>`void visMarker(const tf::Vector3 pos)`<br> Visualize marker in Rviz in respect to odom-frame

>`tf::StampedTransform getTransform(tf::StampedTransform transform, const std::string target_frame, const std::string source_frame)`<br> Calculate homogenous transform from source_frame to target_frame

>`void scanCallback(const sensor_msgs::LaserScan& msg)`<br> Callback-function to subscriber
