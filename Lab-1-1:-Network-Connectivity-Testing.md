1. Open a command prompt on your computer.
1. Run the command ipconfig 
1. SUBMIT: Record the following information for your active network adapter (likely your wireless adapter, but ask if you're not sure) (1 Point).
1. IPv4 Address
1. Subnet Mask
1. Default Gateway
1. SUBMIT: Run the command ipconfig /all. Record the following information for your active network adapter: (1 Point)
1. Physical Address
1. DNS Servers
1. To test connectivity, we often use the ping command. Ping the IPv4 address of your default gateway i.e. ping 192.168.0.1 where 192.168.0.1 is the address you wrote down in step 4 above.
1. SUBMIT: Take Screenshot of Successful Ping of Default Gateway (1 Point)
1. Now test connectivity to an outside source. Run the command ping www.google.com.
1. SUBMIT: Take Screenshot of Successful Ping of www.google.com (1 Point)
 

Network Discovery Lab Part 2
1. In computer networks a diagnostic tool for displaying the route (path) and measuring transit delays of packets across an Internet Protocol (IP) network is traceroute. This is an effective, easy and simple command tool Network Administrators have at their disposal for quick and easy initial diagnosis of their networks.

1. Run the command tracert www.google.com (in Unix-like OS this is traceroute). This command will report each router encountered between your workstation and www.google.com.
1. SUBMIT: How many hops were there between you and google? (1 Point)
1. SUBMIT: Screenshot of tracert results (1 Point)
1. Run the command nslookup. This command line tool is used to querying the Domain Name System (DNS) to obtain domain name or IP address mapping or for any other specific DNS record. This should leave you with a prompt of “>”.
1. Type www.youtube.com. Answer the following:
1. SUBMIT: What is the actual name of www.youtube.com (Links to an external site.) (i.e., the name returned by the nslookup query)?  How many IP addresses are assigned to www.youtube.com? (1 Point)
1. SUBMIT: Take a screenshot of the cmd window and submit. (1 Point)
1. Type www.champlain.edu. Answer the following:
1. SUBMIT: What is the actual name for www.champlain.edu? How many IP addresses are assigned to www.champlain.edu? (1 Point)
1. SUBMIT: Take a screenshot of the cmd window and paste below. (1 Point)
 

Submission Summary
Screenshots and answers to the following in a .doc(x) file:

1. Answers from ipconfig on your computer (1 Point)
> 
1. Answers from ipconfig /all on your computer (1 Point)
1. Screenshot of Default Gateway ping (1 Point)
1. Screenshot of Google ping (1 Point)
1. Answer to tracert question for lab computer (1 Point)
1. Screenshot of tracert from lab computer (1 Point)
1. Answer to nslookup youtube from lab computer (1 Point)
1. Screenshot of nslookup youtube from lab computer (1 Point)
1. Answer to nslookup Champlain from lab computer (1 Point)
1. Screenshot of nslookup to Champlain from lab computer (1 Point)
 

Tech Journal Questions for Lab:
1. Record the following for the ipconfig, ping, tracert, and nslookup commands:
1. What information does each command provide?
1. How do you use each one?
1. Document how you open a command prompt on Windows.