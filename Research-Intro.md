# Intro

This is some introductory bits and pieces that should get you in the loop about what this is and what it is working with.


## Jenkins

Jenkins works in a modular way, being based around different plugins. You need a different plugin for different versiooning systems (Git, TFS), build tools (Gradle for android, MSBuild for Xamarin) and additional features. Think of Jenkins as something pluggable with which you can orchestrate stuff, and that's how we're going to use it. To "orchestrate stuff", you need to *set up a job*

### Setting up a Job
At the top level, Jenkins organizes all of the various tasks required to build software into a job. A job also has metadata associated with it, providing information about the build such as how to get the source code, how often the build should run, any special variables that are necessary for building, and how to notify developers if the build fails.

Jenkins organizes jobs in a directory on the hard disk located at the following path: ~/.jenkins/jobs/[JOB NAME]. This folder contains all the files and artifacts specific to the job such as logs, configuration files, and the source code that needs to be compiled.

Jobs are created by selecting Jenkins > New Job from the menu in the upper right hand corner, as shown in the following screenshot:
![](https://developer.xamarin.com/guides/cross-platform/ci/jenkins_walkthrough/Images/image22.png)

Once the initial job has been created, it must be configured with one or more of the following:
* The source code management system must be specified. ( [Git setup](https://developer.xamarin.com/guides/cross-platform/ci/jenkins_walkthrough/#Using_Git_for_Source_Code_Control))
  * Don't forget to [test the connect](https://developer.xamarin.com/guides/cross-platform/ci/jenkins_walkthrough/#Testing_The_Source_Code_Control_Configuration)
* One or more build actions must be added to the project. These are the steps or tasks required to build the application. ( [Xamarin.Android build action](https://developer.xamarin.com/guides/cross-platform/ci/jenkins_walkthrough/#Building_a_Xamarin.Android_Project)
* The job must be assigned one build trigger – a set of instructions informing Jenkins how often to retrieve the code and build the final project. Check [here](https://developer.xamarin.com/guides/cross-platform/ci/jenkins_walkthrough/#Build_Triggers) for different build triggers in Jenkins, such as `Poll SCM` that we could use

Jenkins will retrieve the entire source code into a special folder called a workspace. This directory can be found inside the folder at the following location:
```
~/.jenkins/jobs/[JOB NAME]/workspace
```
The path to the workspace will be stored in an environment variable named $WORKSPACE.