# Using System Reports to collect crash information
The System Reports tool automatically gathers useful data when an application crashes. This information can be critical in fixing the bug that caused the crash.

### Launching

#### 1) From your desktop's start menu, launch **System Reports** (**System Information** for Mint 22.3 and newer):

<img width="1024" height="647" alt="1-starting-window" src="https://github.com/user-attachments/assets/c545b4e6-4542-4c42-a2a1-651f3ee735ac" />

#### 2) Select **Crash reports** from the sidebar:

<img width="1024" height="453" alt="2-select-crashes" src="https://github.com/user-attachments/assets/031bf71f-8d88-4260-9529-f5e34a093b09" />

#### 3) Select the application entry in the crash list:

<img width="1024" height="392" alt="3-indiv-report-select" src="https://github.com/user-attachments/assets/a233d278-4d1b-4990-a000-3345f865c9b6" />

> ℹ️ **Note:** Many Linux Mint tools are written in Python, so you may see python listed as the application that crashed, instead of your application's name. In these cases try to match the time of the crash listed with the time you experienced the issue.

#### 4) Click the <kbd>Local Files</kbd> button, this will open your file browser to the location where this crash's information is stored:

<img width="171" height="122" alt="4-click-local" src="https://github.com/user-attachments/assets/b6389082-9003-4a93-9cd5-10de2f21267b" />

In the directory you'll find a file named *crash.tar.gz* - this contains all of the available information on this crash, which could prove invaluable to a developer trying to fix it. If you want to see what this information is, you can have a look at the *crash* folder:

- `CoreDump`: This is binary information that a developer can feed into a debugging program to try and reproduce the applications state when the crash occurred. It is not human-readable.
- `Inxi`: This is a text file containing details about your system, some of which may be relevant to the issue you're having. This should *not* contain any personal information.
- `LinuxMintInfo`: This file has some Linux Mint-specific details about your computer. Again, there should not be any personal information here.
- `Packages`: This is a list of all packages installed on your system. There are situations where programs can have unintended interactions, so this can be an important reference when trying to reproduce the crash.
- `StackTrace`: This file contains low level details about what the program was doing at the point of the crash. It's generally incomplete, and of limited usefulness on its own, unless the user had previously installed debug packages for the libraries being used.

#### 5) Upload crash.tar.gz:

The easiest way to make this file available is to attach it to a comment in a Github issue. You should be able to drag-and-drop the file right into the comment section.

<img width="1084" height="431" alt="5-drag-to-issue" src="https://github.com/user-attachments/assets/f4cba47e-b291-40e6-b9ae-4ea783b585c2" />

You can also use the 'attach' button:

<img width="906" height="122" alt="6-attach-button" src="https://github.com/user-attachments/assets/3a3d76db-2ca0-4b1d-8a0a-567cbbd6b06e" />

> ℹ️ **Note:** Github does not allow files larger than 25MB to be uploaded. If your crash report is larger than this, you can use a service like [transfer.sh](https://transfer.sh) to upload the file, and then paste the link into the issue. Cloud storage services can also be used here, such as Dropbox and Google Drive.

## That's it!