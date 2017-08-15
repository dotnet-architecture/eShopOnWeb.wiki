To deploy the eShopOnWeb sample to a local Linux Docker container, from Visual Studio 2017, follow these step-by-step instructions:

1. Clone or download the eShopOnWeb sample to a folder on your local machine.

2. Ensure that you have installed a recent version of [Docker for Windows](https://www.docker.com/docker-windows)

3. Right click on the `Web` project in Visual Studio and select the `Add` menu then `Docker Support`

![Add docker support by clicking Add > Docker Support.](https://user-images.githubusercontent.com/782127/29315440-4e3aa5c6-8191-11e7-9990-cbe50618929d.png)

4. Select `Linux` and click on `OK`.  This will create a new project in your solution called `docker-compose`. This project contains the settings for deploying to Docker. 

![Select Linux in the Docker Support Options dialog](https://user-images.githubusercontent.com/782127/29315441-4e3b65ba-8191-11e7-8a56-910b858d3311.png)

5. Open the `docker-compose.override.yml` from the `docker-compose` project and change the line that reads `80` to read `5106`. This is the port eShopOnWeb is configured to run on. (See the `Program.cs` file for details)

![Update the port override.](https://user-images.githubusercontent.com/782127/29315442-4e3b9184-8191-11e7-9f27-1763ee176c82.png)

6. Press `F5` to run the project or select `Debug` > `Start Debugging` from the menu.

7. Your default browser will start on a random port on localhost which is forwarded to the docker container. 

![The eShopOnline web application running in a Linux container](https://user-images.githubusercontent.com/782127/29315443-4e3b8acc-8191-11e7-87ba-89e4bd40a3bb.png)

## Troubleshooting

You may encounter an error if your Docker for Windows is configured to run Windows containers. This setting change be changed by right clicking on the tray icon and selecting `Switch to Linux containers`

![Change the sort of containers docker uses by default.](https://user-images.githubusercontent.com/782127/29315444-4e3c90ac-8191-11e7-871b-d11d642cf137.png)