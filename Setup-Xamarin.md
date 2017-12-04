# Xamarin Setup

> General note: Follow https://developer.xamarin.com/guides/cross-platform/ci/jenkins_walkthrough/ , it is much more in depth and covers all info here + settings for each plugin, how to install jenkins, Jenkins.APP.

## Required plugins
> Note! Those plugins were specified in [this guide](https://developer.xamarin.com/guides/cross-platform/ci/jenkins_walkthrough/#Installing_Plugins) , and it might ommit key plugins due to installing it through [Jenkins.APP](https://github.com/stisti/jenkins-app). The android setup requires the git and gradle plugins but this doesn't?

* Jenkins MSBuild Plugin – This plugin makes it possible to build Visual Studio and Visual Studio for Mac solutions (.sln) and projects (.csproj).
* Environment Injector Plugin – This is an optional but useful plugin that makes it possible to set environment variables at the job and build level. It also offers extra protection for variables such as the passwords used to code sign the application. It is sometimes abbreviated as the EnvInject Plugin .
* Team Foundation Server Plugin – This is an optional plugin that is only required if you are using Team Foundation Server or Team Foundation Services for source code control.

## Firewall Configuration
In order for tests to be submitted to Xamarin Test Cloud, the computer submitting the tests must be able to communicate with the Test Cloud servers. Firewalls must be configured to allow network traffic to and from the servers located at testcloud.xamarin.com on ports 80 and 443. This endpoint is managed by DNS and the IP address is subject to change.

In some situations, a test (or a device running the test) must communicate with web servers protected by a firewall. In this scenario the firewall must be configured to allow traffic from the following IP addresses:

```
195.249.159.238
195.249.159.239
```