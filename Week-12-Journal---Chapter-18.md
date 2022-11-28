# Chapter 18 reading notes
# Week 12

## Reading Notes

### Security Policy

A security policy is a document that all technology teams in a company follow to keep a consistent set of guidelines and steps with securing managing and building networks.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780134393193/files/graphics/18tab01.jpg)
![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780134393193/files/graphics/18tab01a.jpg)

### Physical Security
Typical physical security includes door locks, cipher locks, keys, guards, and fences, but physical security regarding computers can mean much more.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780134393193/files/graphics/18tab02.jpg)
![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780134393193/files/graphics/18tab02a.jpg)
![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780134393193/files/graphics/18tab02b.jpg)

Some computer data must be printed as part of normal business operations. Some of this printed material must be kept in a locked environment (such as a safe, cabinet, or file cabinet). Outside companies should provide a certificate of destruction or proof of incineration.

### User Education
Malware is software coded to negatively affect a user's system. Below is a char with common forms of malware. 
![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780134393193/files/graphics/18tab06.jpg)

These are some of the common symptoms of the worst malware a virus. 
Image Computer hard drive space is reduced.
Image Applications will not load.
Image An application takes longer to load or function than it used to.
Image Hard drive activity increases (especially when no work is being done by the user and the antivirus scan is not running).
Image An antivirus software message appears.
Image The number of hard drive sectors marked as bad steadily increases.
Image Unusual graphics or messages appear on the screen.
Image Files are missing (deleted).
Image A message appears that the hard drive cannot be detected or recognized.
Image Strange sounds come from the computer.


This only really happens when someone is socially engineered to give away access to the security.  An example of Social engineering is phishing specifically through email. 

### Permissions
[Share permissions](https://learning.oreilly.com/library/view/complete-comptia-a/9780134393193/gloss01.html#gloss01_1122) provide and/or limit access to data across a network. Share permissions are the only way to secure network resources on FAT16 or FAT32 drives.

[NTFS permissions](https://learning.oreilly.com/library/view/complete-comptia-a/9780134393193/gloss01.html#gloss01_826) provide tighter control than shared folder permissions. NTFS permissions can be used only on NTFS drives.


## Teacher Questions
Why would a door lock be problematic to maintain for Skiff 100? Which three physical security controls would you recommend be implemented to protect Skiff 100 if the card access that you currently have was not an option?  Explain your response.

A regular door lock with basic key functionality would be expensive and extremely insecure. If a key were to get into the wrong hands the school would have to change the entire ecosystem.   I would set up a key fob and man trap combo.  You don't have to   

Which form of multifactor authentication could be implemented on Skiff 100 computers to prevent someone from being able to login if they stole credentials?  (Refer back to Table 18.1) Why did you choose those options?

A Smart card and smart token would work wonders.  If the smart card is stolen it can be deactivated and a smart token is another seperatre item like the card. 
