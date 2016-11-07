# What is OWIN Firewall?
OWIN firewall provides a simple OWIN middleware for IP address blocking of your web application or REST API. 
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
# About the Application:
These are the test applications for .net4 and .netCore with the help of Owin Webapp you can  able to use this firewall.
## How to run?
To run this application just clone it, open the source code in Visual Studio and press start to run it. To unblock the particular Ip-addresses go into to the startup of the application and give that Ip-addresses.
With the ever growing use of mobile devices, social networks, cloud-based applications e.g. Azure and intrusions, securing your business’ vital assets is critical. Daenet provides you the Owin firewall that keep running your applications safely.
 
# Debug
When you are blocked not to access a certain website, to unblock it you have to go into the statrtup and remove that Ip-address from the list.
![](https://github.com/daenetCorporation/owinfirewall/blob/master/Images/owinFirewall.jpg)

![](https://github.com/daenetCorporation/owinfirewall/blob/master/Images/owin.png)

# Host OWIN in IIS
In this section, we'll host OWIN in IIS. This option gives you the flexibility and composabity of an OWIN pipeline together with the mature feature set of IIS. Using this option, the OWIN application runs in the ASP.NET request pipeline.  
First, create a new ASP.NET Web Application project. (In Visual Studio 2012, use the ASP.NET Empty Web Application project type.)
![](https://github.com/daenetCorporation/owinfirewall/blob/master/Images/owin01d.png)

