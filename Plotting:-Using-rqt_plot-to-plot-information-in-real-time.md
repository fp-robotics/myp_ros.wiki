To open an rqt_plot window to plot some data from PRob, run the commands:
```bash
export ROS_MASTER_URI=http://<PROB_IP>:11311
rqt_plot
```
Now in the topic window at the top type `/current/data[0]` to add a plot of the first joints current output in real-time.

To open rqt_plot already plotting your desired topics, use the following format:
```bash
export ROS_MASTER_URI=http://<PROB_IP>:11311
rqt_plot /current/data[0] /current/data[1] /current/data[2]
```

___
[Previous Tutorial <<< Actions: Giving advanced commands to the PRob
](https://github.com/fp-robotics/myp_ros/wiki/Actions:-Giving-advanced-commands-to-the-PRob)