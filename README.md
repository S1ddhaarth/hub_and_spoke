Why was I unable to SSH into the spoke virtual machine? Because the SYN_ACK for establishing a TCP connection was not reaching my local machine. It was getting sent to the hub VM :) (Story of my life)

**Spoke and Hub architecture :**

So I spent the other day recreating the spoke and hub network architecture from scratch on Azure.

Resources created : 2 VNets, Subnets in each VNet, 2 VMs, A Custom routing table and NSGs and some other stuff.

So, I first created 2 VNets, then segmented it and placed a subnet in each. Then peered the subnets with each other bi-directionally using the CLI. Created the first VM and placed it in the hub subnet, then created the second VM and placed it in the spoke subnet. Then created a routing table with following param and associated it with the spoke subnet : 
- Address prefix   : 0.0.0.0/0 (To route all the internet traffic)
- Next Hop         : Virtual Appliance (The Hub VM)
- Next Hop address : <--The Hub VM IP -->

After all the setting up and everything, I decided to ping 8.8.8.8 from the spoke VM and while listening on the Hub VM for packets. Sadly, nothing reached it. Turns out Azure would never allow the transit of data through a peering connection if the destination is not an Azure Gateway :( Anyways, pinged the private IP of the hub VM from the spoke and it worked. The packets were routed correctly and was sent through the peering successfully. I was able to capture the packets on the Hub. I will attach screenshots below.

<img width="1920" height="974" alt="spokeandhub" src="https://github.com/user-attachments/assets/9035c477-b1fe-46b3-bb33-adcbdaca1ffe" />

Roottan is the spoke and Broottan(Mein cat) is the hub machine.

