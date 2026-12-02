# Hallway Reports

🇩🇰 [Dansk version](README.md)

A simple app for creating and saving reports per hallway, with notes and photos for each apartment.

> **Update:** The new version will be rolled out as soon as possible.

## New features

- **Backup**
  - Choose what to include: everything, reports only (text), or photos only
  - Choose which hallways to include
  - The app shows how large the file will be
  - Share directly to email or Google Drive (if the device supports it), or save to the device and share from there
- **Fixed code (encryption)**
  - Backups can be locked with a password (AES-256)
  - Choose a code the first time, then use the same one every time
  - The **Suggest code** button generates a strong code automatically
  - You can also type your own code with letters, numbers and symbols
  - **Show code** reveals the code while typing
- **Restore**
  - Bring a backup back into the app from Downloads, email or Google Drive
  - For encrypted files the app asks for the code
  - Older backups can still be restored
- **Security settings**
  - New window, opened with the **Security settings** button on the front page
  - **Change code:** choose a new fixed code, then make a new backup of everything
  - **Remove code (stop encryption):** new backups are made without a code (requires two taps to confirm)
  - Old encrypted files can still only be opened with the code they were made with
- **Language**
  - Switch between **Danish** and **English** with the button on the front page
  - The choice is remembered on the device
  - In the English version, "opgang" is called **Hallway**
- **Reminders**
  - The front page shows when the last backup was made
  - The message turns yellow if a week has passed, or if no backup has ever been made
- **Storage**
  - The app shows how much space it uses
  - Warning if space is running low, or if a change could not be saved
- **Clear feedback**
  - Green text: something went well (e.g. "Saved" and "The file is ready")
  - Red text: something needs fixing (e.g. wrong code)

## Changes

- The six items in the form are now named: **2 left**, **2 right**, **1 left**, **1 right**, **Ground floor left**, **Ground floor right** (in Danish: 2 til venstre, 2 til højre, 1 til venstre, 1 til højre, Stue til venstre, Stue til højre)
- The **Change / forgot code** button has been replaced by **Security settings**
- Messages and buttons now say "device" instead of "tablet" (e.g. **Save to device**), so the app suits any device, not just tablets
- Backups are now saved as a text file (`.txt`), which is easier to share from the device

## Remember

- Reports and photos are stored only on the device, in the browser they were made in
- Make a backup regularly and send it to email or Google Drive
- Write down the fixed code and keep it somewhere safe. Without the code, an encrypted backup cannot be opened
