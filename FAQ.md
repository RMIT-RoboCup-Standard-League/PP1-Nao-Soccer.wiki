The installation manual has been tested on Ubuntu 14.02.2, if you encounter any issues using the manual, you may find solutions here, otherwise please raise a issue in [Issue Register](https://github.com/RMIT-RoboCup-Standard-League/PP1-Nao-Soccer/issues).  
A list of known bugs have been included.
1. If the error message is “cannot find boost library: no such file” that means all boost libraries are downloaded but not copying to the correct directory. So the following command need to be used:  
cp $RUNSWIFT_CHECKOUT_DIR/ctc/boost_libs/* $RUNSWIFT_CHECKOUT_DIR/ctc/ctc-linux64-atom-2.1.4.13/boost/lib/
2. An error was detected in Global.py, which is the runtime python library doesn’t include math module, so I’ve added system path in that file:  
import sys  
sys.path.append('/home/ubuntu/rUNSWift/ctc/sysroot_legacy/usr/lib/python2.7')  
sys.path.append('/home/ubuntu/rUNSWift/ctc/sysroot_legacy/usr/lib/python2.7/lib-dynload')  
sys.path.append('/home/ubuntu/rUNSWift/ctc/sysroot_legacy/usr/lib/python2.7/site-packages')  

3. An error was founded in BehaviourAdapter.cpp. The path for alert_pulseaudio.py was incorrect, and I’ve changed it to /home/Ubuntu/rUNSWift/image/home/nao/whistle/alert_pulseaudio.py  
4. A behaviour module not found issue has been detected. To solve this issue, open the folder in /var/volatile/runswift and remove the file named Visualiser to fix the error.  
5. A permission denied error was found when creating simulated instances using either sim_run or runswift command. This error was fixed by changing access permissions to /var/volatile/runswift folder. The command has been added in the installation manual.  

