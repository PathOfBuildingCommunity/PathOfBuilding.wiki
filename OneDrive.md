## Issue

* Files that are "Available when online" cannot be read if OneDrive is not running, not signed-in, or is paused.
* PoB must be able to read the following files:
  * `Documents\Path of Building\Settings.xml` 
  * `Documents\Path of Building\Builds\*.xml` (or wherever the user has set in PoB's options)

## Solution

* Ensure OneDrive is running, signed-in, and not paused.
* Verify that the files and folders are available by checking the File Explorer icons.

Examples of availability icons:

| <img width="490" height="59" alt="511628211-ef6dae65-5a86-41ef-9b66-27fb1aed8f30" src="https://github.com/user-attachments/assets/138f08eb-ba67-4be6-8234-8c846696b9aa" /> |  
|:--|  
| *File/folder is always available* |  

| <img width="464" height="59" alt="511622754-d6a5370b-b05a-4138-ad23-cb70417d515d" src="https://github.com/user-attachments/assets/35440a5b-c89c-4eb0-87a8-e77b30413ab6" /> |  
|:--|  
| *File/folder ONLY available while OneDrive is running, signed-in, and not paused* |  

| <img width="314" height="51" alt="511626504-3172c169-4f73-47e8-8790-c8cd8466cecd" src="https://github.com/user-attachments/assets/e160d9fb-642f-4952-81d6-d0df4b8b23ca" /> |  
|:--|  
| *File/folder is unavailable!* |  

## Prevention

* When using PoB ensure OneDrive is running, unpaused, and signed-in.  This will ensure that the files are readable in all circumstances.  
* Additionally, you can make the `Path of Building` folder and its contents available regardless of OneDrive's status by following these steps:

 1. Start/unpause OneDrive and sign in
 2. Open your `Documents` folder in File Explorer
 3. Right-click on the `Path of Building` folder
 4. Click on "Always keep on this device".  (If this option doesn't appear OneDrive isn't running.)

**Note:** If you later select "Free up space" on `Documents\Path of Building\` or `Documents`, this setting will be removed.


## Reference

### Examples of errors caused by this issue

| <img width="680" height="260" alt="image" src="https://github.com/user-attachments/assets/7548ac7c-3c51-4c0f-aab7-77966372eabd" /> |  
|:--|  
| *Build directory* |  

| <img width="938" height="169" alt="image" src="https://github.com/user-attachments/assets/26e7322b-bb95-44b6-a732-ebbdffe16b5a" /> |  
|:--|  
| *Settings file* |  

### Steps to reproduce

1. Ensure OneDrive is running
2. Right click on the `Path of Building` folder or its contents -> "Free up space"
3. Pause/close OneDrive

### PoB's default paths

`C:\Users\<YourUsername>\Documents\Path of Building\settings.xml`  
`C:\Users\<YourUsername>\Documents\Path of Building\Builds`  

* If OneDrive has been enabled at some stage:

`C:\Users\<YourUsername>\OneDrive\Documents\Path of Building\settings.xml`  
`C:\Users\<YourUsername>\OneDrive\Documents\Path of Building\Builds`  

## Resource images

### OneDrive icons

| <img width="32" height="32" alt="511648911-54e1defa-d66f-4b8c-ae42-f39d365fa760" src="https://github.com/user-attachments/assets/464abf74-1432-4797-b9b2-22c55437fdd4" /> | <img width="32" height="32" alt="511648945-5f5631d1-78c1-46eb-8752-11638452f7ea" src="https://github.com/user-attachments/assets/9e9c081b-5e31-45a0-bf8e-4e64767c94c9" /> |  
|:--:|:--:|
| *Paused* | *Full, locked, or frozen* |  

### Popups / dialogue boxes

| <img width="359" height="174" alt="511620613-514b1868-754b-4037-b68a-26a6ed2a38b7" src="https://github.com/user-attachments/assets/6cd635e9-c3c3-4e93-b03e-788bf64d0df3" /> |
|:--| 
| *"Metered Network" popup* |


| <img width="356" height="126" alt="511621885-4617b179-374d-42ef-b27b-0a2c51ce7e6d" src="https://github.com/user-attachments/assets/4e054212-93a2-4f89-bf15-462fb516ea6b" /> |
|:--| 
| *Tray menu while paused* |


| <img width="414" height="134" alt="image" src="https://github.com/user-attachments/assets/2bbcde56-0cbd-4312-9195-74ae73c480b8" /> |
|:--| 
| *Opening an offline file in notepad while paused* |


| <img width="258" height="481" alt="511625705-ee48c07c-a8ad-43ce-ac5d-35256c9952a7" src="https://github.com/user-attachments/assets/b02e0167-a513-422e-8e26-130cc13b2642" /> |
|:--| 
| *Right-click menu* |
