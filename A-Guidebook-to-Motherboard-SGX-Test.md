##  Warning:

Please be aware that this test will ERASE YOUR DATA of your original  computer. We STRONGLY recommend you to process this test on your spare  device.

After testing, your Windows system will be replaced by Linux system.  If your computer were to be used for work or other use, please remember  to prepare a Windows installation USB to restore your device afterwards.

Phala WILL NOT be responsible for any hardware or software damage or data loss caused by improper personal operation.

# Tipps:

How to identify your CPU: 

[https://www.intel.com/content/www/us/en/support/articles/000006059/processors.html 13](https://www.intel.com/content/www/us/en/support/articles/000006059/processors.html))

How to identify your motherboard model: 

[https://www.nextofwindows.com/4-ways-to-find-out-whats-the-motherboard-model-inside-your-windows-7-machine 1](https://www.nextofwindows.com/4-ways-to-find-out-whats-the-motherboard-model-inside-your-windows-7-machine)

A brief of all the steps you will take:

1. Make an Installer for Ubuntu;
2. BIOS setting
3. Install Ubuntu;
4. Download our testing files and unzip it;
5. Run the testing

It would take less than 30 minutes.

# Before Starting:

1. Make sure you have a Windows computer or laptop, and a USB larger than 8 GB.

2. Backup all your essential files on your original computer, and make  an Installer for Windows if you want your Windows system back.

3. Download Ubuntu:

    [https://ubuntu.com/download/desktop/thank-you?version=18.04.4&architecture=amd64 6](https://ubuntu.com/download/desktop/thank-you?version=18.04.4&architecture=amd64)

4. Download Rufus:

    [https://github.com/pbatard/rufus/releases/download/v3.9/rufus-3.9.exe 4](https://github.com/pbatard/rufus/releases/download/v3.9/rufus-3.9.exe)

5. Google the key to enter your BIOS setting and start disk selection  (keys could be different according to various vendors). 

   Reference: [https://www.makeuseof.com/tag/enter-bios-computer/ 4](https://www.makeuseof.com/tag/enter-bios-computer/)

# Step 1: Make an Installer for Ubuntu

1. Plug your USB into a USB port on your computer;
2. Open Rufus.exe you just download;
3. Follow the instructions:

Drive Properties ---------------------------------------------

Device: the name of your USB Flash Disk

Boot Selection: click “SELECT”, find where your Ubuntu was downloaded

Partition Scheme: MBR

Target system: BIOS or UEFI

Format Options ---------------------------------------------

Volume label: Leave it

File system: FAT32

Cluster size: 8192 bytes

1. Click “START”. Wait until it’s done.
2. DO NOT REMOVE YOUR USB UNTIL FINISHING.

# Step 2: BIOS Setting

1. Restart your computer, quickly press the key to enter BIOS you’ve checked, until it enters a black or blue page
2. Move your cursor with ↑ ↓ ← → and confirm with Enter
3. Find Security → Secure Boot → Disabled (turn it off);
4. Find Boot → Boot Mode → UEFI → Abled (turn it on);
5. Find Boot Priority → Linpus Lite (or any other name that is different from Windows) → Choose (press Enter) ;
6. Press F10 to save;
7. Wait for it to startup as normal. Then restart your computer. It should be able to enter Ubuntu system.

# Step 3: Install Ubuntu (which will erase your disk)

To install with partition, you might need to follow this instruction:

 [https://itsfoss.com/install-ubuntu-dual-boot-mode-windows/ 2](https://itsfoss.com/install-ubuntu-dual-boot-mode-windows/)

Phala will not be responsible for any later crashes or data loss if you choose this plan.

1. Wait until it jumps out a black page.
2. Choose “Install Ubuntu”.
3. Choose your language.
4. Follow the trivial instructions.
5. Choose “erase disk and install Ubuntu” when it comes to Installation Types.
6. Follow the trivial instructions until it’s fully settled.

# Step 4: Download Testing Files

1. Open Firefox, input: 

[http://files.phala.network/phala-test.zip 18](http://files.phala.network/phala-test.zip)

2. Unzip the file pack to your desktop.

# Step 5: Run Test

1. Open the folder

2. Right click and choose “Open in Terminal” in the margin space.



[![img](https://forum.phala.network/uploads/default/optimized/1X/c60367c300725190b410b40505101e7c7d31511c_2_334x226.png)](https://forum.phala.network/uploads/default/original/1X/c60367c300725190b410b40505101e7c7d31511c.png)



1. Input: sudo ./phala-sgx-init.sh
2. Input your password (note that the cursor won’t move while inputting)
3. Wait until it output like:



[![img](https://forum.phala.network/uploads/default/optimized/1X/4e2cc63e501d2e378a3d2faf93e250506c083bb5_2_407x241.png) ](https://forum.phala.network/uploads/default/original/1X/4e2cc63e501d2e378a3d2faf93e250506c083bb5.png)



1. Input: reboot, waiting for it to restart.
2. Open the folder, and right click, and choose “Open in Terminal” again.
3. Input: sudo ./phala-test.sh
4. Input your password.
5. Wait for it to output the result.

# Step 6: Check results

If it shows like:



[![img](https://forum.phala.network/uploads/default/optimized/1X/e69b788724153910dc2492080ade50d7467b4766_2_624x145.png)](https://forum.phala.network/uploads/default/original/1X/e69b788724153910dc2492080ade50d7467b4766.png)



Congratulations! You are ready to claim our rewards now!

If it shows the phrase below, there might be something wrong and please contact us for technical assistance:

- SGX HW TEST FAILED！ : your computer didn’t pass the test and will not pass the test because it does not support SGX.
- SGX Driver is NOT Readly : Might be caused by driver’s issue or BIOS old version. You may have to contact your vendor help center for more  help.
- Phala.Network TestAPP is Crash! : Check your BIOS setting or contact our team members.
- Test FAILED ： Try to input **sudo ./phala-test.sh** and see if it works. Normally it would need 3-4 times. If it didn’t please contact our team  members for assistance.

# Step7: Send the Result to our Staff
<br><br>

# FAQ
### 1. How do I know if my computer supports SGX?
We create a LIST of CPUs that support SGX settings for you, so if your device is on the list, you can participate in this activity. If any doubt, you can ask our staff.

### 2. How to check the chip on my computer? 怎么查看自己电脑的芯片？

[desktop] -- [my computer] -- right click -- [Properties]

### 3. Can Mac users participate?

Mac is not supported. Thank you for your participation.

### 4. I only have one computer and I don't want to erase everything. What do I do?

We strongly recommend you to erase.<br>

The zoning method is complex and risky.<br>

The computer can't do anything else while Phala's mining program is running.<br>

Therefore, it is recommended that you use a spare computer to participate in our test.<br>

If you do not have a spare device, you may consider buying our miner in the future.



### 5. Why can't I see a disk other than Windows in the boot option?

Format the USB into FAT32 format, then write it again with the software and test.

If that doesn't work out, you may need to change your USB.

### 6. Why did the correct password keep telling me I was wrong after I input the command in the terminal?

When entering a password on an Ubuntu terminal, the password will not appear as ****** as usual, and the cursor will not move. Instead, it will be input in a hidden state. Although it is not displayed, direct input is valid.

Please also pay attention to the case of the password.