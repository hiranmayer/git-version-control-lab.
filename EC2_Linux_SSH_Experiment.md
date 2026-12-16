# Experiment 2: Design and Configure an AWS EC2 Linux Instance Using SSH

## Aim
To design and configure an AWS EC2 instance with a Linux operating system, and demonstrate launching, accessing, and managing the Linux-based virtual machine using SSH.

## Requirements
- AWS account
- Amazon EC2
- Ubuntu Server AMI
- EC2 key pair (.pem file)
- MobaXterm
- Internet connection

## Procedure

### Step 1: Login to AWS
1. Open the AWS Management Console.
2. Sign in to the AWS account.
3. Select the required AWS Region.

### Step 2: Launch an EC2 Instance
1. Search for **EC2** and open the EC2 Dashboard.
2. Click **Launch instance**.
3. Enter the instance name as `MY_EC2`.
4. Under Application and OS Images, select **Ubuntu Server**.
5. Choose an available Ubuntu Server AMI.

### Step 3: Create a Key Pair
1. Under Key pair (login), click **Create new key pair**.
2. Enter the key pair name as `MY_EC`.
3. Select the `.pem` private key format.
4. Click **Create key pair** and securely save the downloaded file.

### Step 4: Configure Network Settings
1. Configure the security group for the instance.
2. Allow SSH traffic on port `22`.
3. For better security, set the SSH source to **My IP**.

### Step 5: Launch the Instance
1. Review the instance configuration.
2. Click **Launch instance**.
3. Open the EC2 Instances page.
4. Wait until the instance state shows **Running** and status checks pass.

### Step 6: Install and Open MobaXterm
1. Download MobaXterm from https://mobaxterm.mobatek.net/download.html.
2. Install and open MobaXterm.
3. Click **Session**, then select **SSH**.

### Step 7: Configure the SSH Connection
1. Copy the instance's **Public IPv4 address** from the EC2 instance details.
2. Enter the address in the **Remote host** field.
3. Enable **Specify username** and enter `ubuntu`.
4. Open **Advanced SSH settings**.
5. Enable **Use private key** and select the downloaded `MY_EC.pem` file.
6. Click **OK** to connect.

### Step 8: Access and Manage the Linux Instance
After the SSH connection is established, run these commands in the terminal:

```bash
whoami
pwd
ls
sudo apt update
```

- `whoami` displays the logged-in user.
- `pwd` displays the current working directory.
- `ls` lists files and directories.
- `sudo apt update` updates the package lists.

## Result
Successfully launched an Ubuntu-based Amazon EC2 instance and accessed the Linux virtual machine remotely using SSH through MobaXterm.

## Note
The EC2 instance and key pair should be kept secure. Stop or terminate the instance after the practical when it is no longer required to avoid unnecessary charges.
