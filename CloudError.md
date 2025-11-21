## Issue

* PoB cannot read a file due to a problem with your **cloud provider** (OneDrive, Dropbox, etc).

## Solution

* Ensure your cloud provider app is running, signed-in, and not paused.
* Verify that the following files are **always available** by checking the status icons in File Explorer (see below), and/or opening the file mentioned in the error popup in Notepad or another text editor.
  * `Documents\Path of Building\Settings.xml` 
  * `Documents\Path of Building\Builds\*.xml` (or wherever the user has set in PoB's options)

## Availability status icons

| <img width="393" height="80" alt="image" src="https://github.com/user-attachments/assets/ee9c6fc5-b9b5-49f8-9bea-18e2f07c3554" /> |  
|:--|  
| ✔️ *File is always available* |  

| <img width="383" height="58" alt="image" src="https://github.com/user-attachments/assets/5d88ebda-d9e7-4703-9496-60db6f939ae9" /> |  
|:--|  
| ⚠️ *File is ONLY available while your cloud provider is running, signed-in, and not paused* |  

| <img width="384" height="58" alt="image" src="https://github.com/user-attachments/assets/74d74f9c-06c4-44a9-8106-fa8cd9f9ed15" /> |  
|:--|  
| ⚠️ *File may not be available, possible problem with your cloud provider* |  


## Example error
<img width="568" height="211" alt="image" src="https://github.com/user-attachments/assets/739fdddd-8512-4acb-a5bb-c4a1c0739328" />



## Provider-specific help

* [OneDrive](https://github.com/PathOfBuildingCommunity/PathOfBuilding/wiki/OneDrive)