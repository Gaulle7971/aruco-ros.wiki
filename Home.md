环境：ubuntu20.04，aruco_ros包，realsense-ros包，easy_handeye包
# 一、指定marker_ID识别3个
## 1. 编辑aruco-ros中src的simple-three.cpp

其中包括3个回调函数和1个main函数：
	image_callback（）；回调图像
	cam_info_callback（）；回传相机参数
	reconf_callback（）；回调配置信息数据
	int main

我们主要编辑**image_callback（）**以及**main（）** 函数

【1】image_callback（）添加marker的发布信息

核心关键：mDetector.detect(inImage, markers, camParam, marker_size)

加入

     else if ( markers[i].id == marker_id3)
        {
          tf::Transform transform = aruco_ros::arucoMarker2Tf(markers[i]);
          br.sendTransform(tf::StampedTransform(transform, curr_stamp,parent_name, child_name3));
          geometry_msgs::Pose poseMsg;
          tf::poseTFToMsg(transform, poseMsg);
          pose_pub3.publish(poseMsg);
        }
【2】编辑main中，添加pose_pub3=nh.advertise<geometry_msgs::Pose>(‘’pose3‘’，100)；

## 2.修改CmakeList文件

【3】加入三句话：

     add_executable(three src/simple_three.cpp src/aruco_ros_utils.cpp)
     add_dependencies(three ${PROJECT_NAME}_gencfg)
     target_link_libraries(three ${catkin_LIBRARIES} ${OpenCV_LIBRARIES})


**注意：在install（TARGETS 记得加入自己包的名字如three）**
## 3.修改three_realsense.launch文件

对照double.launch 和 single_realsense.launch修改
【4】markid修改：
            
            <arg name="markerId1"        default="1"/>;
            <arg name="markerId2"        default="2"/>;
            <arg name="markerId3"        default="3"/>;
            <arg name="marker_frame1"    default="aruco_marker_frame"/>;
            <arg name="marker_frame2"    default="aruco_marker_frame2"/>;
            <arg name="marker_frame3"    default="aruco_marker_frame3"/>;
【5】加入节点信息，注意**node处加入output=‘’screen‘’，否则cout和ROS_INFO失效**

        <param name="marker_id1"          value="$(arg markerId1)"/>;
        <param name="marker_id2"          value="$(arg markerId2)"/>;
        <param name="marker_id3"          value="$(arg markerId3)"/>;  
        <param name="camera_frame"        value="camera_color_frame"/>;
        <param name="marker_frame1"       value="$(arg marker_frame1)" />;
        <param name="marker_frame2"       value="$(arg marker_frame2)" />;
        <param name="marker_frame3"       value="$(arg marker_frame3)" />;
        <param name="parent_name"         value="camera_color_frame" />;
        <param name="child_name1"         value="$(arg marker_frame1)" />;
        <param name="child_name2"         value="$(arg marker_frame2)" />;
        <param name="child_name3"         value="$(arg marker_frame3)" />;

# 二、识别多个二维码，不指定编号，并找到最短距离发布tf
## 【1】在aruco-ros中src的simple-three.cpp中的image_callback()函数中detect之后修改：
 
     for(unsigned int i=0; i&lt;markers.size(); ++i)
      {
        geometry_msgs::Pose poseMsg;
        double now_distance;
        tf::Transform transform = aruco_ros::arucoMarker2Tf(markers[i]);
        now_distance=transform.getOrigin().length();
        br.sendTransform(tf::StampedTransform(transform, curr_stamp,
                                              parent_name, child_name));
        tf::poseTFToMsg(transform, poseMsg);
        ROS_INFO("in 1 ");
        if(now_distance&lt;last_distance)
        {
          flag=i;
          last_distance=now_distance;
          ROS_INFO("in 2 ");
        }
        // but drawing all the detected markers
        markers[i].draw(inImage,Scalar(0,0,255),2);
      }
      ROS_INFO("in 3 ");
      //publish
      geometry_msgs::Pose poseMsgfinal;
      ROS_INFO("nearest id is : %d",markers[flag].id);
      try{
        tf::Transform transform = aruco_ros::arucoMarker2Tf(markers[flag]);
        ROS_INFO("4 ");
        br.sendTransform(tf::StampedTransform(transform, curr_stamp,
                                              parent_name, child_name));
        tf::poseTFToMsg(transform, poseMsgfinal);
        pose_pub1.publish(poseMsgfinal);
      }
      catch(Exception &amp;ex){
        ROS_INFO("%s",ex.what());
      }
## 【2】修改three_realsense.launch文件

把之前加入的markid节点都删掉；

把node param中回传参数的child name改成一个；其他多个mark的都删掉，parent保持不变；