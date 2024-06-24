In the vast landscape of the internet, a hidden world of devices is waiting to be discovered. These devices, ranging from servers and routers to webcams and printers, are often accessible to anyone with the right tools and knowledge. This is where Shodan comes into play – a powerful search engine that uncovers these internet-accessible devices, providing a wealth of information and passive reconnaissance opportunities. 

# **What is Shodan?** 

Shodan has been described as a search engine for hackers, but its true potential lies in its ability to assist security professionals and researchers in identifying vulnerable systems and potential attack vectors. It is a valuable resource for passive reconnaissance, enabling users to gather crucial information about internet-connected devices. 

Devices that Shodan can find
 
Shodan’s capabilities span a wide range of internet-accessible devices. Here are just a few examples:

> * Servers
 
> * Routers
 
> * Switches
 
> * Printers on public IP
 
> * Webcams 

> * Gas station pumps
 
> * VoIP phones
 
> * SCADA devices
 
With Shodan, the possibilities are vast and varied. It’s a treasure trove of information waiting to be explored.

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/4f25c01a-5995-49c0-9a28-de2a07de3867)

## **How to Use Shodan?**

Using Shodan is a relatively straightforward process. Here’s a step-by-step guide to help you get started:

1. Visit the Shodan website [Shodan](https://shodan.io/) and click on “Login or Registration” to create an account and log in. 

2. Once logged in, you’ll be presented with a search bar. This is where you can enter your queries to find specific devices or information.
 
3. Shodan offers various search filters that allow you to refine your search. Some of the basic filters include: 

Port: Search by a specific port number.

`Net: Search based on an IP or CIDR range.`

`Hostname: Locate devices by their hostname.`
 
`OS: Search by the operating system running on the device.`
 
`City: Locate devices by city.`
 
`Country: Locate devices by country.`
 
`Geo: Locate devices by coordinates.`
 
`Org: Search by organization.`
 
`Before/After: Delimit search results by timeframe.`
 
`Hash: Search based on banner hash.`
 
`Has_screenshot:true: Filter search results based on the presence of a screenshot.`
 
`Title: Search on the basis of text within the title.`

These filters help narrow down your search and provide more targeted results. 

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/6c5a1488-144c-448a-b87c-d216af4d6477)

## **Searching with Shodan**

Now that you know how to use the search filters, let’s explore some examples of how you can search for specific devices or information using Shodan.

**Example 1: Find devices that run a specific port**

To search for devices running on a specific port, simply enter the port number in the search bar. For example, to find devices running on port 6667, you would enter:

`port:6667`

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/43af75e5-a57d-42a4-bb7c-dde7317c3e5b)

**Example 2: Look for devices with a specific OS and port**

`os:windows 2003 port:445`

**Example 3: Search for devices by country and keyword**

To locate devices in a specific country and with a specific keyword, you can use the “country” and “keyword” filters. For example, to find Cisco devices in Costa Rica, you would enter: 

`cisco country:CR`  

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/7151cd2e-0d84-40ca-89ea-5a68b0af05ea)

**Example 4: Search by company, OS type, and location**

Shodan allows you to search for devices based on the company, operating system, and location. For instance, to find Apple devices running Linux in India, you would enter:

`org:apple os:linux country:IN`

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/77f3f217-9a3e-4259-8502-6873e4160ab2)

**Example 5: Search for title details and keywords**

If you’re looking for specific details mentioned in the title of a device, you can use the “title” filter. For example, to find devices related to cameras with the default settings, you would enter:

`title:camera default`

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/306e5cb6-372e-44aa-8d03-91ee6786eafe)

## **Analyzing the Results**
 
Once you’ve searched, Shodan will exhibit a list of outcomes matching your query. Let’s take a closer look at how to analyze and interpret the information provided.
 
**Device Details**
 
When you click on a result, Shodan will display various details about the device. This information typically includes:

> * **IP address**

> * **City** 

> * **Country** 

> * **Organization** 

> * **Internet Service Provider (ISP)**
  
> * **Operating System**
   
> * **Last Update**
  
> * **Autonomous System Number (ASN)** 

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/8146d412-4801-4d27-a2e2-447e97fe5d15)

**Vulnerability Scanning Results**

In some cases, Shodan may display vulnerability scanning results for a device. This can provide valuable insights into potential security weaknesses that could be exploited.

**Open Ports**

Shodan also shows a list of open ports discovered on the device. Each port listing may contain additional information about the protocol and even useful configuration details.

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/691daa34-8780-4fd6-9cc3-f33cc724e3d7)

## **Reporting and Data Analysis**

Shodan offers additional features that can enhance your research and analysis:

**Downloading Data**

If you want to download the search results, Shodan allows you to do so by clicking on “Download Results.” Keep in mind that downloading results may require credits, so use them wisely.

**Creating Reports**

Shodan also provides the option to create reports of your search results. Simply click on “Create Report” to generate a report that you can download and analyze further.

**API and CLI**

For more advanced users, Shodan offers an API and a command-line interface (CLI) that provide additional functionality and flexibility. The API allows you to integrate Shodan’s capabilities into your own applications, while the CLI provides a convenient way to interact with Shodan from the command line.

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/4dcd4ad3-a838-413a-9f13-4c38d0c50ffa)

Once you have installed shodan use the following command.

`shodan init <your_shodan_api_key>`

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/e180db3b-f79c-47a8-bdd2-d53854cde9b0)

Now, we can start using shodan. Number of tasks can be done using the command line . To get further information, click on the help menu using the following command. 

`shodan –h`  

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/234566d0-8fed-4df1-8b4f-d5d6e3c1990b)

Now, use the following command, to get information related to the host : 

`shodan host <ip>`  

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/354fd1c9-0438-4801-9d5d-d10c87b77c1b)

### **Shodan Maps and Images**

Shodan goes beyond text-based results and provides additional visual tools to enhance your exploration:

**Shodan Maps**

It is a graphical map interface that allows you to visualize the geographical distribution of your search results. It provides a unique perspective on the global presence of internet-accessible devices.

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/260c7cb0-d3ae-4c5e-bb30-c81c09129ced)

**Shodan Images**

Shodan Images is a feature that displays screenshots or images captured from various sources, such as VNC, Remote Desktop (RDP), RTSP, webcams, and X Windows. It offers a glimpse into the visual interface of these devices.

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/f2c5c143-6a02-4871-8dac-d8add4760072)

**Exploit Search**

Shodan provides a basic exploit search function that allows you to search for known vulnerabilities within its database. This can be a useful feature for security researchers and professionals looking to identify potential targets or gather information about specific exploits.

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/d5ca1186-90b4-42bc-b35c-9d5745f5e0a2)

## **View API Stats and Network Monitoring**

Shodan offers additional tools and services to further enhance your experience:

**View API Stats**

Shodan provides a tool that shows detailed information about your API usage. This allows you to monitor and track your usage, ensuring that you have the necessary resources to support your research.

The Shodan API also makes it possible to get a distribution of values for a property using a concept called facets. A facet is typically named after a matching property and lets you see how many results there are for a given property value. Filters let you narrow down search results while facets let you see the big picture of the results. 

For example, here is a list of the top 50 cities in the U.S. that are running SSH:
 
`shodan stats --facets city:50 ssh country:US` 

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/18e78f61-1c43-4f35-be23-5fb497ba5cf6)

**Network Monitoring**
 
Shodan’s network monitoring feature allows you to keep track of the devices you have exposed to the internet. It provides notifications, scanning capabilities, and complete visibility into your connected devices. 

Navigate to monitor.shodan.io and click on the setup network monitor tab and enter the desired network name and range to monitor 

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/20ca92db-bf0c-4178-9c94-04e2acc43a5c)

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/13d065f1-bef2-4240-9e80-028bf607366c)

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/afa02510-0dea-4f22-9534-20e7cff61d23)

Once done, click on the dashboard and we can see that we got additional information about the network we just added. 

## **ICS Radar and Honeypot Score** 

Shodan offers specialized tools that cater to specific areas of interest: 

> * **ICS Radar** 

ICS Radar is a 3D map of Industrial Control Systems (ICS) devices found by Shodan’s extensive crawling capabilities. It provides insights into the distribution and prevalence of ICS devices around the world. 

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/57131b40-a0a0-4762-883c-0ae66f706476)

> * **Honeypot Score** 

The Honeypot Score service assigns a score to an IP address, indicating the probability of it being a honeypot. This can help researchers identify potentially malicious or suspicious devices. 

![image](https://github.com/Redfox-Secuirty/Discovering-Internet-Accessible-Devices-with-Shodan/assets/173128884/164cb0a0-e826-4a20-ae02-a8e25dae0684)

> * **Useful Shodan Queries** 

To help you get started with Shodan, here are some useful queries that can assist you in finding specific types of devices: [Shodan Queries](https://github.com/jakejarvis/awesome-shodan-queries)

### **TL;DR**
 
Shodan is a powerful search engine that opens the door to a hidden world of internet-accessible devices. By utilizing its search filters, you can uncover a vast array of information and potential vulnerabilities. Whether you’re a security professional, researcher, or simply curious about the devices connected to the internet, Shodan offers a unique perspective and invaluable insights into the ever-expanding digital landscape. 

Remember, with great power comes great responsibility. Always use Shodan ethically and responsibly, respecting the privacy and security of others. Happy searching! 

Disclaimer: The information provided in this article is for educational purposes only. The authors and publishers do not endorse or condone any unauthorized access, hacking, or illegal activities. Always obtain proper authorization before accessing any device or system.

[Redfox Security ](https://redfoxsec.com/) is a diverse network of expert security consultants with a global mindset and a collaborative culture. If you are looking to improve your organization’s security posture, [contact us](https://redfoxsec.com/contact-us-2/) today to discuss your security testing needs. Our team of security professionals can help you [identify vulnerabilities and weaknesses in your systems, and provide recommendations to remediate them.](https://redfoxsec.com/services/) 

“Join us on our journey of growth and development by signing up for our comprehensive [Courses](https://academy.redfoxsec.com/)


