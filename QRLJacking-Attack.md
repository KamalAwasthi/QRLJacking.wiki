##  What is QRLJacking Attack?
QRLJacking or Quick Response code Login Jacking is a simple-but-nasty attack vector affecting all the applications that relays on “Login with QR code” feature as a secure way to login into accounts, In a simple way, It’s all about convincing the victim to scan the attacker’s QR code.


##  QRLJacking Attack Flow
Here’s how the QRLJacking attack works behind the scenes:


1. The attacker initial a client side QR session and clone the Login QR Code into a phishing website
“Now a well crafted phishing page with a valid and regularly updated QR Code is ready to be sent to a Victim.”
2. The Attacker Sends the phishing page to the victim. (a lot of efficient attack vectors are going to be clarified later in the paper)
3. The Victim Scans the QR Code with a Specific Targeted Mobile App.
4. The Attacker gains controls over the victim’s Account.
5. The service is exchanging all the victim’s data with the attacker’s session.

![](https://github.com/OWASP/QRLJacking/blob/master/blob/images/AttackFlow.JPG?raw=true)

Figure(1) How QRLJacking Attack works

##  QRLJacking Implications
### Accounts Hijacking
QRLJacking attack gives the ability to the attackers to apply a full accounts hijacking scenarios on the vulnerable Login with QR Code feature results in accounts stealing and reputation affection.

###  Information Disclosure
By the time the victim scans the QR code he is giving the attacker much more information like for example (his accurate current GPS location, Device type, IMEI, SIM Card Information and any other sensitive information that the client application presents at the login process)

###  Callback Data Manipulation
When the attacker receives the data which we clarified in the “Information Disclosure” point, Some of these data are used to communicate to the service server to clarify some information about the user to be used later in the user’s application unfortunately sometimes these data are exchanged over the network in unencrypted shape which make it easy to be controlled by the attacker so he can alter or even remove it.

As an example, WhatsApp is sending back the browser version, OS version and the current location of the browser. Thanks to QRLJacking attack, these data is now on the attacker’s side, Attacker can intercept and alter these data to poison the login logging date on the victim side. see figure (2) and figure (3)
![](https://github.com/OWASP/QRLJacking/blob/master/blob/images/WhatsappSentBack.JPG?raw=true)

Figure(2) WhatsApp Application logging data was manipulated on the victim side. 
Disclaimer: This issue was reported on Sep 28, 2015 under their Support website and we got no reply (Report Numbers: 22730155, 22808794 and 24029036)

![](https://github.com/OWASP/QRLJacking/blob/master/blob/images/BurpCallBack.JPG?raw=true)

Figure(3) Burpsuite Proxy intercepting the callback data in the attacker’s side while the QR is generated
Disclaimer: This issue was reported on Sep 28, 2015 under their Support website and we got no reply (Report Numbers: 22730155, 22808794 and 24029036)