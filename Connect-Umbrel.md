## Umbrel

[Umbrel](https://umbrel.com/) is an OS for running a personal server in your home. Self-host open source apps like Nextcloud, Bitcoin node, and more.

### How to connect BitBanana using LND and Tor:

    - Open the "Lightning Node" app on your umbrel
    - Use the three dots in the top right and select "Connect wallet"
    - Choose gRPC(Tor) as mode
    - Scan the QR-Code with BitBanana or copy/paste the lndconnect URL

### How to connect BitBanana using LND and Clearnet + Tailscale:

    - Install the tailscale app on your umbrel
    - Install the tailscale app on your android phone
    - Create a tailscale account
    - Open the "Lightning Node" app on your umbrel
    - Use the three dots in the top right and select "Connect wallet"
    - Choose gRPC(Tor) or gRPC(Local Network) as mode
    - Scan the QR-Code with BitBanana or copy/paste the lndconnect URL
    - In BitBanana go to the "Manage Nodes" section and select the newly added node
    - Click on edit connection data
    - Replace the Host with the IP address that is shown when you open the Tailscale app on your umbrel.
    - If you want the Tailscale VPN to automatically start whenever you use the node, choose Tailscale under VPN-Automation.
    - Uncheck verify certificate (if you don't want to uncheck this, you will have to add the Tailscale IP to "tlsextraip=" in your lnd.conf and regenerate the certificate)
    - Save the changes