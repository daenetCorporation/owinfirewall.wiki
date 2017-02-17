# What is OWIN Firewall?
OWIN firewall provides a simple OWIN middleware for IP address blocking of your web application or REST API. 
These repo contains two applications. One is implemented for .NET 4 and another one for .Net Core. By default this OWIN middleware block all IP addresses.
To specify addresses, which do not need to be blocked (whitelisted) go into to the startup of the application and give that Ip-addresses as shown in the code below:

```c#
public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
{
   loggerFactory.AddConsole(Configuration.GetSection("Logging"));
   loggerFactory.AddDebug();
   app.UseOwinFirewall(new Daenet.Owin.OwinFirewallOptions(new List<string>()
  { "81.207.142.79", "::1", "localhost", "222.111.228.225/27" }));
     app.UseMvc();
  }
```
This example demonstrates how to enable a specific IP addresses and range of addresses by using of CIDR specification.

#How to Block and Unblock IP Address
To unblock an Ip-address should go into the startup of the program and type that particular IP address in the list to have an access on it. In the following picture you can see it
![](https://github.com/daenetCorporation/owinfirewall/blob/master/OwinFirewallASP.NetCore/OwinIpList.JPG)

# If the local IP Address is unblocked 
if the local ip address is unblocked in the ip blocking list, then it will display the following page
![](https://github.com/daenetCorporation/owinfirewall/blob/master/Images/owin.png)
# In case when access is being denied
This web page will appear when the IP address is blocked for a perticular application.
![](https://github.com/daenetCorporation/owinfirewall/blob/master/Images/owinFirewall.jpg)

#How to add Nuget Package to the application
After cloning the project add the nuget package to the solution. To make it applicable, do the following: open the prompt window, build the solution and create nuget package by typing the command ```dotnet pack``` it will create the .nupkg files in the debug folder of OwinFirewall. 
![](https://github.com/daenetCorporation/owinfirewall/blob/master/Images/AddNugetPackageToApplication0.png)
Copy the .nupkg files in any other folder. Now open the solution in Visual Studio, by right clicking on the refrences of OwinFwWebApp it shall open you the NuGet Package Manager. In package source box entre the path of the folder where you copied your .nupkg files, it shows you the OwinFirewall nuget package. Finally install the owinFirewall pakage.
![](https://github.com/daenetCorporation/owinfirewall/blob/master/Images/PackageManager.png)
![](https://github.com/daenetCorporation/owinfirewall/blob/master/Images/Package1.png)