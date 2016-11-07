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

#How to Block and Unblock Ip-Address
When you are blocked not to access a certain website, to unblock it you have to go into the statrtup of the program and remove that Ip-address from the list. In the following picture you can see it
![](https://github.com/daenetCorporation/owinfirewall/blob/master/OwinFirewallASP.NetCore/OwinIpList.JPG)

This page is showing that your access has been denied
![This page is showing that your access has been denied]
![](https://github.com/daenetCorporation/owinfirewall/blob/master/Images/owinFirewall.jpg)

![](https://github.com/daenetCorporation/owinfirewall/blob/master/Images/owin.png)

# Host OWIN in IIS
In this section, we'll host OWIN in IIS. This option gives you the flexibility and composabity of an OWIN pipeline together with the mature feature set of IIS. Using this option, the OWIN application runs in the ASP.NET request pipeline.  
First, create a new ASP.NET Web Application project. (In Visual Studio 2012, use the ASP.NET Empty Web Application project type.)
![](https://github.com/daenetCorporation/owinfirewall/blob/master/Images/owin01d.png)

