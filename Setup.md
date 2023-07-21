## Important
BitBanana is for node operators. It is a remote control for your lightning node running on a different device. If you don't have a node and don't plan to setup one, this app is not what you are looking for. Please be fair and don't give a bad rating in this case. You wouldn't rate a movie because you don't have a TV...

## Node compatibility
At the moment BitBanana is **only compatible with LND.**  
Support for other lightning implementations is planned for future releases.

## Node setup
There are lots of different ways how a node can be setup.
This documentation will only cover the part of connecting BitBanana to your node, once it is already fully setup. 

## General connection process
After your node is setup you need to provide BitBanana with the necessary information to connect. 

The required information is:
- The host and port
- A certificate  (for secure communication, not needed when tor is used)
- A macaroon file  (permission handling for LND node)

This information must be provided to BitBanana as a lndconnect string.  
The lndconnect string can be either copy/pasted or scanned if it is provided as QR-Code.  
How to get access to the lndconnect string depends on the project you used to setup your node.
As the QR-Code is very dense, sometimes the QR-Code won't scan. Please fall back to copy/paste in these cases.

**Attention:**  
The lndconnect string contains all information needed to access the funds of your LND node.  
Keep it confidential and do not save it anywhere.

## Connection strategies
BitBanana can be connected in different ways.

### Clearnet
Using clearnet is very fast, but exposes your IP address. The IP address for your node also needs to be static which can get complicated for the average Joe.

### Tor
Using the Tor network provides you with the highest privacy, but it is really slow and sometimes not reliable when the network is down.
Another advantage is that you do not need a static IP address for your node as this is handled by the tor service.  

**If your focus is on privacy, this is the recommended solution.**

### Clearnet + Tailscale or Zerotier
Using Tailscale or Zerotier is a very cool alternative. This method is as fast as clearnet and no static IP is required as Tailscale or Zerotier basically emulate a local network of your devices over the internet. While the traffic itself is end to end encrypted and even these services themselves cannot read it, you will still provide your IP addresses to that services. Therefore it is less private than Tor. 
 
**If your focus is on performance, this is the recommended solution.**


## Detailed connection instructions
Depending on the project you used to setup your LND node, connection steps may vary.  
Here are the guides for the most commonly used projects: (alphabetically ordered)

[BTCPay](https://github.com/michaelWuensch/BitBanana/wiki/Connect-BTCPay)  
[myNode](https://github.com/michaelWuensch/BitBanana/wiki/Connect-myNode)  
[nodl](https://github.com/michaelWuensch/BitBanana/wiki/Connect-nodl)  
[Raspiblitz](https://github.com/michaelWuensch/BitBanana/wiki/Connect-Raspiblitz)  
[Start9](https://github.com/michaelWuensch/BitBanana/wiki/Connect-Start9)  
[Umbrel](https://github.com/michaelWuensch/BitBanana/wiki/Connect-Umbrel)  