

Sep1 install JAVA
Press Ctrl+Alt+T to open terminal, follow the below steps to get started:

1.) If you’ve already installed OpenJDK in Ubuntu Software Center. Remove it by running this command:
sudo apt-get purge openjdk*

2.) To add the ppa, run:


sudo add-apt-repository ppa:webupd8team/java
Then update:


sudo apt-get update

3.) To install Oracle Java 8:

sudo apt-get install oracle-java8-installer

To install Oracle Java 7:(Recommend)

sudo apt-get install oracle-java7-installer

OR To install the Java 6:

sudo apt-get install oracle-java6-installer

Sep2 install eclipse

1. Move the package to /opt/ folder.
# sudo mv eclipse-SDK-4.2.1-linux-gtk.tar.gz /opt/
2. Use the command line to extract the tar.gz package.
# cd /opt/
# sudo tar xzvf eclipse-SDK-4.2.1-linux-gtk.tar.gz
3.Create a desktop file and place it into /usr/share/applications
# sudo gedit /usr/share/applications/eclipse.desktop
Copy the following to the eclipse.desktop file

[Desktop Entry]

Name=eclipse

Type=Application

Exec=bash -i -c /opt/eclipse/eclipse

Icon=/opt/eclipse/icon.xpm

Terminal=false

Note: Do replace “/opt/eclipse/” with your Eclipse path. “bash -i -c /opt/eclipse/eclipse” is to source ROS and start your IDE, then your IDE will run with ROS environment. 
Save the file, and grant it with:
sudo chmod 777 eclipse.desktop
Open the dash (Alt+F2), and search “eclipse” from it, you can see your Eclipse now:

4. Creating Eclipse project files

Go to your catkin workspace directory and run catkin_make with options to generate Eclipse project files:(Important for Debug and Run)


cd ~/catkin_ws
catkin_make --force-cmake -G"Eclipse CDT4 - Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug -DCMAKE_ECLIPSE_MAKE_ARGUMENTS=-j8 .
Sometimes you can use catkin_make --force-cmake -G"Eclipse CDT4 - Unix Makefiles"

catkin_make command will make cmake to generate several Eclipse files in the build/ folder, with these files you can import the catkin project into Eclipse IDE. 
3. Importing the project into Eclipse
Start Eclipse from your Eclipse launcher, select File --> Import --> Existing projects into workspace, hit next, then browse for your catkin_ws directory (just select workspace directory). Do NOT select Copy projects into workspace. Then finish. 
If you haven't created any package, you may follow Writing a Publisher/Subscriber (C++) to create a package with source files before we test our environment. 


our project construction may be looked like this, the [Source directory] contains your source code, you may edit the code under this directory later. 
You can build your project inside Eclipse with Ctrl+B. 
This for 
In Eclipse, right click the project, click properties -> C/C++ general -> Preprocessor Include Paths, Macros etc. Click the tab "Providers" and check the box next to "CDT GCC Built-in Compiler Settings [ Shared ]". 
Afterwards, right click the project, select Index -> Rebuild. This will rebuild your index. Once this is done, usually all includes will resolve. 