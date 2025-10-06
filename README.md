# AICE-Tutorial

## How to Get Connected to the AICE Lab

Follow these steps to establish a connection to the AICE Lab:

1. **Download WireGuard:** [https://www.wireguard.com/install/](https://www.wireguard.com/install/)

2. **Create a New Tunnel:**
   - After installing WireGuard, click the dropdown arrow next to "Add Tunnel" and select "Add empty tunnel".
   - Name it anything (e.g., "AICE-Lab-Tunnel").
   - Copy the **Public Key** from the tunnel configuration.
   - Send the Public Key to **karim3** on Discord.

3. **Configure the Tunnel:**
    - Wait for **Preshared Key** and use that to replace the tunnel:

        ```
        [Interface]
        PrivateKey = <INSERT PRIVATE KEY>
        Address = 172.19.50.102/24
        DNS = 172.20.0.1

        [Peer]
        PublicKey = A9Fo9ieB52+JIdbjni2kz0fk6kRND/VaKERynrBALl4=
        PresharedKey = <INSERT PRESHARED KEY>
        AllowedIPs = 172.20.0.0/16, 172.19.5.0/24
        Endpoint = 65.242.55.46:51820
        ```

4. **Important: Disconnect from University Networks:** Before turning on the VPN, ensure you are *not* connected to any of the **UNIVERSITY’S NETWORKS!!**  The McGowan and Main Building networks have a firewall that prevents connection. This may also apply to dorm networks but it has not been tested yet.  Use alternatives such as your phone's mobile hotspot or another network.

   > *We are waiting for a response from IT for a fix to this problem.*

5. **Connect to the AICE Lab Server:**
   - Open a browser and navigate to **172.20.0.10:8006** to login to the proxmox server.
   - Use the following credentials:
     - **User:** root
     - **Password:** C@pit0l2025AI$

   > *Putting passwords on GitHub is fine as users need to connect to the VPN first.*

6. **Working with VM Nodes:**
   - Once connected, you should see three proxmox nodes.
   - These nodes are intended ***only*** for creating VMs for hosting simple applications.
   - When creating a VM:
     - Give it an appropriate name.
     - Set the storage to **cephfs always**.
     - Select the .iso for the VM.  To upload your own .iso, click on the cephfs for the server you want to use, then iso images > upload/download from url

7. **GPU Servers:**
   - You should also see GPU servers.
   - These are the primary servers for training and deploying workloads.
   - You can use Docker or Kubernetes to containerize applications.
   - **DO NOT USE THE ROOT DIRECTORY** - I will create a custom username/namespace for you.
