# Chapter 18 reading notes
 
## Malware Removal

check 1. Identify symptoms. Customer’s normally can't identify they has a virus or malware.

Check 2. Quarantine the infected system. Disconnect the system from the network or disable the wireless NIC.
Check 3. To disable Windows System Restore from the System Control Panel > select Properties > in the left pane, select System protection > select the appropriate disk > select Configure > select Turn off system protection (Vista/7) or disable system protection (Windows 8/10) > OK > OK.

Check 4. Try updating the antimalware software or have to use another system to research your support options from your antivirus/antimalware software vendor. Scan the system for security issues using the updated software. Some antivirus software vendors have images that can be downloaded and used to create bootable antivirus discs or flash drives.

## Digital Security Certificates

A digital certificate is used to information. The CA certification authority  is the sender (the device or person who originated the communication). A digital certificate typically contains a public key (a key used with a private key so that messages can be unencrypted), sender information, and the length of time the certificate is to be considered valid.
 [www.hacker.com](http://www.hacker.com/) uses an invalid security certificate. The certificate is not trusted because the issuer certificate is unknown.
 [www.watchout.com](http://www.watchout.com/) uses an invalid security certificate. The certificate is not trusted because it is self-signed.

Firewalls
   firewall can be either a software application or hardware, and should be implemented for any computer that connects to another network, especially a computer that connects to the Internet. A firewall keeps hackers from accessing a computer that connects to the Internet. A software firewall is a good solution for individual computers. A hardware firewall is a good solution for home and business networks. Both can be used concurrently  Options chosen through the Action Center Control Panel affect this ACL. [Port forwarding](https://learning.oreilly.com/library/view/complete-comptia-a/9780134393193/gloss01.html#gloss01_926) is a term used when a packet is allowed through the firewall based on a particular port number/protocol. [Port triggering](https://learning.oreilly.com/library/view/complete-comptia-a/9780134393193/gloss01.html#gloss01_929) is a similar concept. Port triggering allows data into a computer temporarily based on a configured situation.

Whitelists And Blacklists

    DMZ
In a corporate environment, a firewall can create an area called the demilitarized zone ([DMZ](https://learning.oreilly.com/library/view/complete-comptia-a/9780134393193/gloss01.html#gloss01_307)). Servers such as web or application servers can reside in the DMZ. Customers can use that server without having to be let into the part of the network where the sensitive corporate data resides.

A DMZ could also be created by having two firewalls, with one firewall connected to the route, as shown before, and the DMZ connected to that firewall and to a second firewall.

NAT/PAT

Remote Access To Network Devices

To share a folder other than the Public folder, use Windows Explorer (Vista/7)/File Explorer (Windows 8/10) > right-click or tap and briefly hold on the folder name > Share (Vista)/Share with (7, 8, 10). Type the name of the person and click Add. You can do one of the following at this point:

Image If the computer is attached to a network domain, select the arrow to the right of the textbox > Find > type the name of the person with whom you want to share the folder > Check Names > OK.

Image If the computer is on a workgroup, click the arrow to the right of the textbox, select the appropriate name, and click Add. If the name does not appear, click the arrow to the right of the textbox, and click Create a new user to create the user account.

Image If the computer is part of a HomeG froup, you can select Homegroup (Read) or Homegroup (Read/Write) and the folder will be shared with the appropriate permissions. In Windows Home and Starter editions, you can only join a HomeGroup, not create one.

An alternative method is to locate the folder using Windows Explorer (Vista/7)/File Explorer (Windows 8/10) > right-click or tap and briefly hold on the folder icon > Properties > Sharing tab > select the Share... button. [Figure 18.19](https://learning.oreilly.com/library/view/complete-comptia-a/9780134393193/ch18.html#ch18fig19) shows this window in Windows 7.

Wireless Network Security Overview (stop at 'MAC Address Filtering')

The original 802.11 standards define two mechanisms for wireless security: authentication and data confidentiality. The two types of authentication are open and shared key. [Open authentication](https://learning.oreilly.com/library/view/complete-comptia-a/9780134393193/gloss01.html#gloss01_843) allows a wireless network device to send a frame to the access point with the sender’s identity (MAC address). Open authentication is used when no authentication is required. [Shared key authentication](https://learning.oreilly.com/library/view/complete-comptia-a/9780134393193/gloss01.html#gloss01_1120) requires the use of a shared key, which is a group of characters that the wireless network device and access point must have in common.

Information security properties: It is generally accepted that information security contains three properties: confidentiality, integrity, and availability. 
Information states: Information is not a static entity. It exists in processing (i.e., RAM), storage (i.e., on disk), and transmission (i.e., on the wire). Therefore, it must be safeguarded appropriately in each.
Security measures: Organizations must apply security measures in order to effectively mitigate risk to their information assets.


