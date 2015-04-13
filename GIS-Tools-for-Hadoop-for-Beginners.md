#Tryout GIS Tools for Hadoop with a Virtual Machine
This tutorial will walk you through the steps of setting up a virtual machine (VM) and running GIS Tools for Hadoop - without a cluster! This example is oriented towards users using Windows. 

##Requirements
- A virtual machine with a Hadoop Environment. We used the [Hortonworks Sandbox](http://hortonworks.com/products/hortonworks-sandbox/#overview) with [VirtualBox](https://www.virtualbox.org/wiki/Downloads)

  >At the time of writing, we had errors installing HDP v2.2, while HDP v2.1 worked well

Once you have downloaded a VM and Hadoop Environment, complete the set-up instructions by following the steps in the installation [guide](http://hortonworks.com/products/hortonworks-sandbox/#install). 

###Optional
- [Cygwin](https://cygwin.com/install.html)

In addition the Cygwin open ssh plugin (not turned on by default in standard install) is required to prevent errors.

##Instructions

1. Open the VM and click the green`show` arrow, your VirtualBox should look like:

 ![](BegTutorialImages/Image1.png)
   
   >   If you do not have the Hortonworks Sandbox listed on the left, you will need to add it - follow the installation guide  [instructions](http://hortonworks.com/products/hortonworks-sandbox/#install).

2. Make note of the IP address - this will allow you to access the Sandbox later using ssh.
   > ssh root@127.0.0.1 -p 2222

 ![](BegTutorialImages/Image2.png)

3.  Type `Alt + F5` and complete the `username: root` and `password: hadoop`.
 
4. Type `ls` and push enter, you will see the files listed in the folder `root`.

5. Make a folder named `esri-git` to hold the github project, type: `mkdir esri-git` and push enter.

6. Type `ls` and enter again and you will see the newly created folder.

7. Type `cd esri-git` to enter the newly created directory.
 
 ![](BegTutorialImages/Image3.png)
 
8. You are now going to [clone the github repository](http://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository). Since VirtualBox does not recognise the web address "www.github.com" we will need to find the IP address of github.com. In either Windows Command Prompt or Cygwin type: `ping github.com`
Once a ping has been returned, push `Ctrl + C` to stop the responses. Make note of the IP address. 
 > Here it would be 190.30.252.131
 
 ![](BegTutorialImages/Image4.png)

9. In VirtualBox type : 

   `git clone git@xxx.xx.xxx.xxx:Esri/gis-tools-for-hadoop.git` where `xxx.xx.xxx.xxx` is the IP address from Step 8.

10. You have now cloned the GIS Tools for Hadoop toolkit. If you would like to work in Cygwin (which is much easier to use): continue on, if not: skip to step 14.

11. In Cygwin type `ssh root@127.0.0.1 -p 2222` (From Step 2)

 ![](BegTutorialImages/Image5.png)

12. Enter the password: `hadoop`

13. Change directories if needed (`cd esri-git`)

14.  You are now able to complete the the [sample](https://github.com/Esri/gis-tools-for-hadoop/tree/master/samples/point-in-polygon-aggregation-hive). Completing the sample succesfully means that everything is installed correctly, and will give you a good intro of how to use the framework.

