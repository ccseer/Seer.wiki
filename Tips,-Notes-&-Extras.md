## Under what circumstances will Seer be connected to the Internet?

- Implicitly
  - When you preview a markdown file, the program will request the network to pull online images. This applies to all html content.
  - `Desktop version only` Seer needs the network to check your license key. However, it only happens when you are trying to **activate** Seer. Once done, there will be no requests for the following verification.
  - `Desktop version only` When Seer is opened, the program will make a network request to check for updates within one minute.
    - If the option `Automatically check for updates` is unchecked, the request will not happen.
- Explicitly
  - Downloading plugins or everything similar to this action, the connections are made by the 3rd party softwares, such as your default browser.

<br/>

## Limitation of Microsoft Store version

> [Desktop version](http://www.1218.io/seer/order.html) is recommended.

1. Unable to respond in Open/Save dialog due to the MS Sandbox
2. New version is released 2~7 days later than the Desktop version due to the certification process
3. Possibly, Seer may not be able to save the INI files (currently, it can be solved by manually moving the these INI files to the Seer folder under the Documents)
4. Possibly, Seer may exit automatically during the sleep of system
5. I don’t have any control over licenses purchased through the Microsoft Store.
   - This means I’m unable to perform actions such as deactivation, license revocation, or removal of devices for Store purchases — these are all managed entirely by Microsoft.

<br/>

## Versions

![](res/2022-12-17-20-59-05.png)

- With `U`: you are running a version from [Microsoft Store](https://apps.microsoft.com/store/detail/seer-pro/9PGVFJBVBZWX?hl=en-us&gl=us)
- Without `U`: it's the Desktop version from the [website](http://1218.io)
- With `+`: Seer is running as Administrator
- Without `+`: running without privilege

<br/>

## Get logs and crash files

1. Open File Explorer, press <kbd>Win</kbd> <kbd>E</kbd>
2. Copy `%TEMP%/Seer` and paste, enter

   ![](res/2022-12-17-20-54-33.png)

3. If everything goes right, there will be a `Seer.log`. If the program has crashed before, there will also be a `dmp` file
4. Open the `About` window, click on the address to send an email. It would be even more grateful if you can provide the detailed steps to reproduce the bug~

<br/>

## Customize the path of INI files

Some cases where Seer may fail to read and write configuration files correctly, resulting in settings not taking effect. In such cases, manually changing the configuration file location can resolve the issue.

### Steps to follow:

1. Exit Seer.
2. Open the **Documents** folder.
3. Paste `%USERPROFILE%/Documents` into the address bar of the file manager to directly access this folder.
4. Create a new folder named **Seer**, then inside this folder, create a new empty text file.
   - For the **Desktop version**, rename the file to **config.ini**.
   - For the **Store version**, rename the file to **uwp.ini**.
5. Reopen the program. Seer will now read and write configuration to this file.

Similarly, you can also create a **user.ini** file in the `%USERPROFILE%/Documents/Seer` folder to change the path of the custom configuration.
