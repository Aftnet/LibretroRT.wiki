Xbox one does not allow sideloading of non store apps the same way Windows 10 on desktop and mobile does.

To install RetriX you will need to enable development mode and use the Xbox's device portal.

# Enabling development mode

Follow the instructions [here](https://www.windowscentral.com/how-activate-dev-mode-your-xbox-one-console) to enable development mode on your Xbox. A Windows dev membership is required and costs about 20 USD at the time of writing.
More information from Microsoft [here](https://docs.microsoft.com/en-us/windows/uwp/xbox-apps/devkit-activation)

# Enabling the device portal

Go to Dev Home and then find the section titled "Remote Management". Click the button under this labelled Manage Xbox Device Portal:

![Manage device portal button](https://i.imgur.com/oZUsZBj.png)

Once the Device Portal is opened, tick the "Enable Xbox Device Portal" tick box.

It is recommended to also tick the "Require authentication to access Xbox Device Portal" tick box. This will make the Set Username and Password button appear. Not doing so opens the device portal to anyone in the same network as your Xbox

![Device portal settings](https://i.imgur.com/cZnjUR8.png)

# Sideloading via the device portal

Point your browser to the Xbox One's IP address and port as shown in the dev home (something like https://192.168.0.123:12345). You will receive a warning about untrusted SSL certificate: ignore it and proceed (how to do so depends on which browser you are using).

Eventually you will reach the Xbox One device portal: click the green "Add" button

![Xbox device portal](https://i.imgur.com/muWWRng.png)

Click the "choose file" button and select RetriX's package file from your PC, then click next and follow the on screen prompts.

![Sideload appx on Xbox One](https://i.imgur.com/6H6PqWc.png)

RetriX will appear in the "My apps" section of the dash *when booting in dev mode*. You will not be able to access it when booting in retail mode.
