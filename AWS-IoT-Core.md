# Introduction
AWS IoT core provide a cloud service to connect IoT devices to other devices and AWS cloud services. For this, AWS makes available all the configuration and development tools to integrate IoT devices, you can use different operating systems and programming languages ​​(Java, Python, C++, Node.js).
[Here](https://docs.aws.amazon.com/iot/latest/developerguide/iot-gs.html) you can find the IoT Core documentation needed to use this tool.

# Basic Configuration

## Create an AWS account

First of all, it is necessary to create an account at [AWS Console](https://aws.amazon.com/console), it is possible to use the AWS tools for free for a period of 12 months, for this you have to register the information of a credit card and additional take into account not to exceed the limits of use of services to avoid unexpected charges 😊

## Approach to AWS IoT Core

After creating the account, you must log in at [AWS Console](https://aws.amazon.com/console) and enter the "**IoT Core**" section from the search bar.

On the left panel of the page you can find several tools that will allow you to verify the activity of the different devices connected to "IoT Core" in addition to the configuration and generation of certificates necessary for the device.

The “Monitor” section is useful to verify the successful connections and the messages published by the clients, this as a debug tool to verify that a device was connected correctly.


![image](https://github.com/andref796/IoT/assets/14837860/72f2f2c0-33a9-4aae-bc9d-472063a787a4 width="400")


In the "**Test**" section you can simulate an MQTT client either to send or receive messages under an established topic.

Within the "**Settings**" section there is the necessary information about the endpoint associated with the account, this endpoint is vital to establish the connection between the devices and AWS IoT.

## Create a Policy

Enter inside "**AWS IoT/Security/Certificates**" and select "Create Policy" 

![image](https://github.com/andref796/IoT/assets/14837860/bb87eac1-d133-4069-a4d2-c5da052ea6e5)

Write a proper name to the policy and Within "**Policy document**" in the "Policy effect" fields select "Allow" and in "Policy action" and "Policy resource" put an "*", this represents that all actions and resources are available for this policy.

Finally select the “Create” option.

## Create certificates

Now to create the certificates of the device to be used within "IoT Core" we must select the path "**AWS IoTManage/All devices/Things**" and select the option "Create things"

![image](https://github.com/andref796/IoT/assets/14837860/cf214096-3fb5-4770-845e-1758f91d3da9)

Select the option “Create single thing” with a custom “Thing name” in this case it will be “RPI3” without altering any of the default options.

In the “Device certificate” section, select the option “Auto-generate a new certificate (recommended)”

Then select the policy that we created in the previous step to guarantee device access to IoT services.

![image](https://github.com/andref796/IoT/assets/14837860/948b50fc-113e-4e20-9eec-93c2177871cb)

Selecting the “Create thing” button will open a contextual menu to download the necessary certificates and keys, this will be the only opportunity to save this information.

For the moment we will save it in a "Certificates" folder to later send it to the device.

In total, 5 files must be downloaded: 
* Device certificate(*.pem.crt)
* the two public and private keys (*.pem.key) 
* Two Root CA Certificates (*.pem)

![image | 50x50](https://github.com/andref796/IoT/assets/14837860/b6b31fdc-e6f9-40ee-b5fb-e62fa0f03395)

Finally the "Thing" will be created !!!!