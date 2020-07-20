In this tutorial, you'll learn how to connect MXChip Board(AZ3166) with Sonar sensor, cleanse data using ML of Stream Analytics, and display it in Power BI in a few simple steps.

## What you need
1. [Azure DevKit](https://microsoft.github.io/azure-iot-developer-kit/)
2. Sonar Sensor. You'll need a sonar with analog output. I used LV-MaxSonar-EZ1 Ultrasonic Range Finder, you can get from Amazon for under 0
3. Azure Account and a small budget to run Stream Analytics.
4. Breakout Board Adapter for AZ3166. I used Keyestudio  board; you can buy it on Amazon for under 0

##  Hardware

![Image](http://borisbrodsky.com/wp-content/uploads/2020/07/board_map-1024x664.png)

Connect breakout board to your sonar sensor as shown on the above diagram. I selected to use Analog input 5 that maps to connector 4 on Keyestudio board.

##  Software
###  Deploy Code and Provision Azure IoT Hub

1. Update your device to the latest firmware version and connect it to the internet. Please follow this link.
2. Open VS Code, click F1 and click Git: Clone, select this repository: https://github.com/brodbor/mxchip-inventory-managment.git
3. In VS Code, click F1 and start typing "Provision Azure Services", select "Azure IoT Device Workbench: Provision Azure Services....". Follow  the guide to complete IoT Hub and Device provisioning 


![](http://borisbrodsky.com/wp-content/uploads/2020/07/iot-config-3.gif )

4. Now that you have IoT Hub provisioned, you need to configure connection strig on the device. click F1 and start typing "Azure IoT Device Workbench: Configure Device Settings". Select Config Device Connection String > Slect IoT Hub Device Connection String.
5. Click F1 and select "Azure IoT Device Workbench: Upload Device Code"
6. Test Deployment. Expand AZURE IOT HUB node, right click on az3166 device and select "Start Monitoring build-in Event Endpoint"

![](http://borisbrodsky.com/wp-content/uploads/2020/07/test_iot_hub-1024x706.png )


### Provision Stream Analytics 

1. Navigate to "IoTHubInput.json" file, under the StreamAnalytics folder and update its content as shown below. Select details of recently provisioned IoT Hub.

![](http://borisbrodsky.com/wp-content/uploads/2020/07/asa-configuration1-3.gif)

2. Configure Power BI output. Open "powerBIoutput.json" file and update it with your Power BI details

![](http://borisbrodsky.com/wp-content/uploads/2020/07/asa-configuration.gif)