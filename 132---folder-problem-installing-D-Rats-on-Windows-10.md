# Affected systems:
- Windows 10 with onedrive service enabled
- up to D-Rats 0.3.9 it 

# Symptoms
D-Rats complains of a missing folder (C:\Users\YOUR USER\OneDrive\Desktop\D-RATS Shared) at the first run after the install.

# Solution
- turn off OneDrive 
- manually create the drats Share folder "D-RATS Shared" in:
     C:\Users\YOUR USER\OneDrive\Desktop\

Now you have 2 options, either:
- open D-Rats, and from Config menu select a folder of your choice for d-Rats downloads.
- restart onedrive and force it not move or sync the folder you just created it

NOTE: THIS GUIDE could not solve the issue depending on your Windows 10 configuration.

