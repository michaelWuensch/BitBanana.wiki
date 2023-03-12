## Lighting implementation compatibility
At the moment BitBanana is **only compatible with LND.**  
Support for other lightning implementations is planned for future releases.

## General connection process
After your node is setup you need to provide BitBanana with the necessary information to connect. 

The required information is:
- The host and port
- A certificate  (for secure communication, not needed when tor is enabled)
- A macaroon file  (permission handling for LND node)

This information must be provided to BitBanana as a lndconnect string.  
The lndconnect string can be either copy/pasted or scanned if it was provided as QR-Code.  
How to get access to the lndconnect string depends on the project you used to setup your node.
As the QR-Code is very dense, sometimes the QR-Code won't scan. Please fall back to copy/paste in these cases.

**Attention:**  
The lndconnect string contains all information needed to access the funds of your LND node.  
Keep it confidential and do not save it anywhere.

## Connection strategies
BitBanana can be connected in different ways.

### Clearnet
Using clearnet is very fast, but exposes your IP address. This IP address for your node also needs to be static which can get complicated for the average Joe.

### Tor
Using the Tor network provides you with the highest privacy, but it is really slow and sometimes not reliable when the network is down.
Another advantage is that you do not need a static IP address for your node as this is handled by the tor service.  
**If your focus is on privacy, this is the recommended solution.**

### Clearnet + Tailscale or Zerotier
Using Tailscale or Zerotier is a very cool alternative. This method is as fast as clearnet and no static IP is required as Tailscale or Zerotier basically emulate a local network of your devices over the internet. While the traffic itself is end to end encrypted and even these services themselves cannot read it you will still provide your IP addresses to that services. Therefore it is less private than Tor.  
**If your focus is on performance, this is the recommended solution.**


## Detailed instructions per project
Connection instructions for different projects: (alphabetically ordered)


### BTCPay:

[BTCPay](https://btcpayserver.org/) is designed for merchants that want to accept bitcoin payments.
It is open source and supports on-chain and lightning payments.


#### How to connect BitBanana:
No detailed info available. Please help to add this information. :)

### myNode:

[myNode](https://mynodebtc.com/) aims to be the easiest way to run a dedicated, easy to use, Bitcoin Node and Lightning Wallet!

#### How to connect BitBanana:
No detailed info available. Please help to add this information. :)

    In your the myNode GUI, open the LND Connect page and enter your myNode password. 
    In BitBanana, scan the QR code in the "gRPC Local IP" tab.

### nodl:

[nodl](https://www.nodl.it/) is an open-source project aimed at providing users with the tools to be financially sovereign through the use of hardware and software that respects your privacy.

#### How to connect BitBanana:

No detailed info available. Please help to add this information. :)


### Raspiblitz:

The [RaspiBlitz](https://github.com/rootzoll/raspiblitz) is a do-it-yourself Lightning Node running together with a Bitcoin-Fullnode on a RaspberryPi and a nice display for easy setup & monitoring.

#### How to connect BitBanana:

No detailed info available. Please help to add this information. :)

### Umbrel:

[Umbrel](https://umbrel.com/) is an OS for running a personal server in your home. Self-host open source apps like Nextcloud, Bitcoin node, and more.

#### How to connect BitBanana using Tor:

    - open the "Lightning Node" app
    - use the three dots in the top right and select "Connect wallet"
    - choose gRPC(Tor) as mode
    - scan the QR-Code with BitBanana or copy/paste the lndconnect URL

#### How to connect BitBanana using Clearnet + Tailscale:

    - install the tailscale app on your umbrel
    - install the tailscale app on your android phone
    - create a tailscale account
    - open the "Lightning Node" app on your umbrel
    - use the three dots in the top right and select "Connect wallet"
    - choose gRPC(Tor) or gRPC(Local Network) as mode
    - scan the QR-Code with BitBanana or copy/paste the lndconnect URL
    - in BitBanana go to the nodes screen and select the newly added node
    - click on edit connection data
    - replace the Host with the IP address that is shown when you open the Tailscale app on your umbrel.
    - uncheck verify certificate (if you don't want to uncheck this, you will have to add the Tailscale IP to "tlsextraip=" in your lnd.conf and regenerate the certificate)
