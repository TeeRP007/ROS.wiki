****ROS-Publisherand-Subscriber wiki!****

   Open new terminal

      roscore

   Open another terminal

      rosrun your_package subscriber.py

   Open another terminal

      rosrun your_package publisher.py

****ROS-Publisherand-Subscriber speech synthesis wiki!****

   Sample code and execution

       roscore

       rosrun rchomeedu_speech google_tts.py

       rostopic pub -1 /input std_msgs/String “hello world”
