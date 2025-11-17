![image](https://github.com/user-attachments/assets/825f97d3-91e6-4be2-8faa-86842daaa297)
<h1>Configuring a virtual machine and remote desktop (Azure)</h1>
This tutorial outlines the implementation of Azure Virtual Machines and remote desktop.<br />



<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop


<h2>Operating Systems Used </h2>

- Windows Server 2022
- Windows 10 



<h2>Deployment and Configuration Steps</h2>
<h2>CREATING VIRTUAL MACHINE</h2>


1. Visit Azure
- Go to azure.microsoft.com.

2. Sign Up for a Free Account
- Sign up for a free 30-day subscription.
- Create a username and password for your tenant.
- Access the portal anytime at portal.azure.com using your credentials.
<img width="1340" height="723" alt="Screenshot 2025-11-17 at 3 29 16 PM" src="https://github.com/user-attachments/assets/3c882529-f782-4341-af27-ddf73261f85f" />







3. Create a Resource Group
- In the search bar, type "Resource Groups" and click on "Create Resource Group".
<img width="1340" height="723" alt="Screenshot 2025-11-17 at 3 41 04 PM" src="https://github.com/user-attachments/assets/6f3288d9-e1bf-4e32-a166-eb43ef0b82e8" />



- Enter a name for your resource group.
- Under "Resource Details," choose your desired region.
- Click "Review + Create." After validation, click "Create" to set up the resource group.
<img width="1340" height="723" alt="Screenshot 2025-11-17 at 3 44 15 PM" src="https://github.com/user-attachments/assets/76373f99-3f1a-4a9d-9d5c-fdbf847c7a8c" />





4. Create a Virtual Machine
- In the search bar, type "Virtual Machines."
<img width="1340" height="723" alt="Screenshot 2025-11-17 at 3 45 18 PM" src="https://github.com/user-attachments/assets/7feb6bfc-1703-4a65-9963-4d5edcec583f" />


- Click "Create," then select "Azure Virtual Machine."
<img width="1340" height="723" alt="Screenshot 2025-11-17 at 3 46 52 PM" src="https://github.com/user-attachments/assets/0c3c74e3-b03c-4152-b3db-850d9d462192" />


- In the creation form:
- Select your Azure Subscription and the Resource Group you just created.
- Name your Virtual Machine.
- Choose the same region as your resource group.
<img width="1340" height="723" alt="Screenshot 2025-11-17 at 3 48 58 PM" src="https://github.com/user-attachments/assets/54b417ea-6146-44b7-ae11-f7bd0febe0b9" />


- Select your desired Operating System under "Image."(windows 10 pro)
- Pick the desired Size for your virtual CPU.(Standard D2s_v3 - 2 vcpus, 8 GiB memory)
<img width="1340" height="723" alt="Screenshot 2025-11-17 at 3 51 27 PM" src="https://github.com/user-attachments/assets/00e681e1-c47e-417c-a7bb-6f0d9c0ed8d7" />



- Create a username and password for the Administrator account.
- Check the licensing box.
Click "Review + Create." After validation, click "Create." This may take a few minutes.
<img width="1340" height="723" alt="Screenshot 2025-11-17 at 3 54 05 PM" src="https://github.com/user-attachments/assets/f6b1de1a-8138-47de-af49-ccf9b4cebaef" />



Congratulations on creating your Virtual Machine!

 
 <h2>Remote access</h2>


1. Access Your Virtual Machine
- In the search bar, type "Virtual Machines" or find it under the "Azure Services" tab.
- Click on the name of the VM you created to access the overview page.
<img width="1340" height="723" alt="Screenshot 2025-11-17 at 3 56 57 PM" src="https://github.com/user-attachments/assets/72148c47-6585-4285-9691-3d959e679983" />


- Note the Public IP Address displayed.
<img width="1334" height="681" alt="Screenshot 2025-11-17 at 4 01 00 PM" src="https://github.com/user-attachments/assets/23a9b380-a21b-44e1-ad85-b0872975f974" />








3. For Mac Users
- Download "windows app" from the App Store (it's free).
![image](https://github.com/user-attachments/assets/5225a579-c0df-471d-a912-30c2bce1459b)


- Open the app and click the + sign to Add PC.
![image](https://github.com/user-attachments/assets/a950947a-cc2d-404c-bb54-a1df316fdf06)


- Enter the public IP address under "PC Name."
<img width="470" height="539" alt="Screenshot 2025-11-17 at 4 03 17 PM" src="https://github.com/user-attachments/assets/315fd39a-3db1-4d30-80a6-0a9106545ffc" />




- Under "Saved PC," enter the VM's username and password.
- Click continue.
![image](https://github.com/user-attachments/assets/2a52a822-9186-450c-adb5-cb7fe9ae0578)

4. Connecting to Your VM
![image](https://github.com/user-attachments/assets/6773ccfd-31b0-40eb-bd90-161b7e6e8820)


<h2>Deleting Your Virtual Machine</h2>

1. To delete your VM and associated resources:
- Go back to the Azure portal.
<img width="1335" height="680" alt="Screenshot 2025-11-17 at 4 06 44 PM" src="https://github.com/user-attachments/assets/8f6ee7a5-60d0-45ba-8351-b10c507438b1" />


- Navigate to your Resource Group.
- Delete the resource group and any related folders (e.g., NetworkWatcherRG).
(RG-network-activitie)
<img width="1335" height="680" alt="Screenshot 2025-11-17 at 4 08 45 PM" src="https://github.com/user-attachments/assets/bbc02a49-cd37-4954-8092-4539917650a7" />



And that's it! You've successfully created, accessed, and deleted a Virtual Machine on Azure.
