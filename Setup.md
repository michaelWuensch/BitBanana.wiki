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

### Tor
Using the Tor network provides you with the highest privacy, but it is really slow and sometimes not reliable when the network is down.
Another advantage is that you do not need a static IP address as this is handled by the tor service.

### Clearnet
Using clearnet is very fast, but exposes your IP address. You also need to have a static IP address which can get really complicated for the average Joe.

### Clearnet + Tailscale or Zerotier
Using Tailscale or Zerotier


## Detailed instructions per project
Connection instructions for different projects: (alphabetically ordered)


### BTCPay:

BTCPay is designed for merchants that want to accept bitcoin payments.
It is open source and supports on-chain and lightning payments.

Visit the [website](https://btcpayserver.org/)

How to connect BitBanana:
No detailed info available. Please help to add this information. :)

### myNode:

myNode aims to be the easiest way to run a dedicated, easy to use, Bitcoin Node and Lightning Wallet!

Visit the [website](https://mynodebtc.com/)

How to connect BitBanana:
No detailed info available. Please help to add this information. :)
[Guide](https://mynodebtc.com/guide/zap)


### nodl:

nodl is an open-source project aimed at providing users with the tools to be financially sovereign through the use of hardware and software that respects your privacy.

Visit the [website](https://www.nodl.it/)

No detailed info available. Please help to add this information. :)

How to connect BitBanana:

    Go to the LND tile
    LND Configuration
    gRPC (Zap) QR-Code (hidden for your safety, don't show if anyone's watching)
    click show / hide button


### Raspiblitz:

Build your own Lightning Node on a RaspberryPi with a nice Display.

Visit the [website](https://github.com/rootzoll/raspiblitz)

How to connect BitBanana:

    Go to the MOBILE menu
    Choose ZAP_ANDROID
    follow the instructions

### Umbrel:

Umbrel is an OS for running a personal server in your home. Self-host open source apps like Nextcloud, Bitcoin node, and more.

Visit the [website](https://umbrel.com/)

How to connect BitBanana using Tor:

    - open the "Lightning Node" app
    - use the three dots in the top right and select "Connect wallet"
    - choose gRPC(Tor) as mode
    - scan the QR-Code with BitBanana or copy the lndconnect URL

How to connect BitBanana using Clearnet + Tailscale:

    - install the tailscale app on your umbrel
    - install the tailscale app on your android phone
    - create a tailscale account
    - open the "Lightning Node" app on your umbrel
    - use the three dots in the top right and select "Connect wallet"
    - choose gRPC(Tor) as mode
    - scan the QR-Code with BitBanana or copy the lndconnect URL
    - in BitBanana go to the nodes screen and select the newly added node
    - click on edit connection data
    - replace the Host with the IP address that is shown when you open the Tailscale app on your umbrel.
    - uncheck verify certificate (if you don't want to do this, you will have to add the above IP to -tlsextradomains in your lnd.conf and regenerate the certificate)
