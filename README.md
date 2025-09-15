<h1 align="center">🏢 Building an Office Network</h1>

<p align="center"><b>Simulating an office network with Accounts & Delivery Departments using Cisco Packet Tracer</b></p>

---

## 🎯 Project Objectives
- Design and configure a simple office network for two departments (Accounts & Delivery).  
- Apply subnetting to divide the given network into two subnets.  
- Configure a central router to enable inter-department communication.  
- Verify connectivity through testing (ping/traceroute).  

---

## 🏗️ Network Design
<p align="center">
The topology consists of:
</p>

- One **Router**
- Two **Switches**  
- End Devices (**PCs & Printers**)  

<p align="center">
  <img src="https://github.com/user-attachments/assets/f7f2c878-82be-4807-ac77-b1f1332b70b6" width="500"/>
</p>

---

## 🔢 IP Addressing Scheme
Given Network: **192.168.40.0/24**  
We require **2 subnets** → borrow **1 bit**  

### Formula  
Formula: 2 
n
  = number of subnets, where 'n' is the number of borrowed network bits.

Calculation: 2 
1
  = 2. You will borrow one bit from the last octet.

New Subnet Mask: The new subnet mask is 255.255.255.128 because the one borrowed bit adds 128 to the default subnet mask (255.255.255.0).

| Department  | Network ID     | Valid Hosts                  | Broadcast Address |
|-------------|----------------|------------------------------|------------------|
| Accounts    | 192.168.40.0   | 192.168.40.1 – 192.168.40.126 | 192.168.40.127  |
| Delivery    | 192.168.40.128 | 192.168.40.129 – 192.168.40.254 | 192.168.40.255  |

<p align="center">
  <img src="https://github.com/user-attachments/assets/9232e465-91b7-4814-93db-959a48aa25a0" width="400"/>  
  <img src="https://github.com/user-attachments/assets/3c4fb7d6-bbb5-4770-8b47-b8c0922c741e" width="400"/>
</p>

---

## ⚙️ Configuration Steps

Step‑by‑step explanation:
Drag devices into Packet Tracer workspace.
Connect devices using copper straight‑through or cross‑over cables as required.
Assign IP addresses to PCs.
Configure router interfaces.
Save and verify configuration.

![Screenshot 2025-09-15 at 9 10 25 AM](https://github.com/user-attachments/assets/32352051-3fb4-4c60-93a8-1f5c715a6ee1)
![Screenshot 2025-09-15 at 9 04 25 AM](https://github.com/user-attachments/assets/00ba1f12-6ccc-4d08-96e6-fb847b209a30)
![Screenshot 2025-09-15 at 9 15 59 AM](https://github.com/user-attachments/assets/023a13b2-b657-43ca-b722-84948debeeb4)
![Screenshot 2025-09-15 at 9 35 33 AM](https://github.com/user-attachments/assets/590a3596-8348-4f86-8345-eae5b8c8d7b2)
--
## ✅ Testing & Verification

To verify that the configuration is working correctly, use the command prompt on one of the PCs in the Accounts department to ping a device in the Delivery department.

![Screenshot 2025-09-15 at 9 20 56 AM](https://github.com/user-attachments/assets/195aedf2-5fba-4812-9c11-f4968934623b)
--
## 📊 Results & Observations
Full Connectivity Achieved

- The project successfully achieved full connectivity. As demonstrated by the ping test from the Accounts network (192.168.40.0) to the Delivery network (192.168.40.128), all packets were sent and received without any loss. This confirms that the router interfaces were correctly configured with their respective IP addresses and subnet masks, allowing for proper inter-subnet communication.

## Challenges and Solutions

- Subnetting Errors: A common challenge is making an error in subnetting calculations, which can lead to incorrect network IDs or valid host ranges. Double-checking the 2n
formula and the resulting subnet mask is crucial to prevent this.

- Incorrect Gateway: Devices will not be able to communicate with other subnets if the default gateway is configured incorrectly. It must be set to the router's interface IP address for that specific subnet. Ensuring each PC's gateway was correctly set was a key step in troubleshooting.

- Router Interface Shutdown: A frequent mistake is forgetting to use the no shutdown command on the router interfaces. This command is necessary to bring the interface up and enable it to pass traffic. If a ping fails, checking the interface status is a vital troubleshooting step.
  
## 🧩 Reflection & Learning
- This project was an excellent way to apply fundamental networking concepts in a practical setting. The process reinforced the importance of systematic problem-solving in network design. The key takeaways include:

- Subnetting is Foundational: The project highlights that proper subnetting is the foundation of an efficient and well-organized network. Incorrect subnetting will cause the entire network to fail.

- IP Configuration Hierarchy: The project demonstrated the hierarchy of IP configuration, from the router interfaces that connect different networks to the end devices that rely on those interfaces as their gateway to communicate with the rest of the network.

- The Value of Verification: The ping command is a simple yet powerful tool for verifying connectivity. The project underscored the importance of testing each configuration step to isolate and resolve issues early on. This methodical approach is critical in real-world network administration.

- Packet Tracer as a Learning Tool: Cisco Packet Tracer proved to be an invaluable tool for hands-on learning, allowing for experimentation and practice without the need for physical hardware.
