
![](https://github.com/rhm-samples/data-explorer-operator/raw/main/_images/Data-Explorer.png)



Data Explorer provides ready to use pre-configured data science environment for experimentation.Bringing the promise of notebooks to Kubernetes and OpenShift as an Operator pattern. Deploy in the cloud or your data center or local laptop with ready to use data and notebooks without burdening yourself with installation details. You can work as team or use your own project namespace.
*** 

Table of Contents
Pre-Requisites
>> Types of Installation
How to Install Operator 
How to access Dashboard.


## Installation Types

### Default: 

When user installs Data Explorer Operator , the Operator deploys Data Explorer Dashboard with default configurations. Following are the default  configurations:

> **_CPU : 2_**

> **_Mem: 8Gi_**

**Note**: This is the minimum CPU and Memory required for the dashboard to function.

### Custom: 
To deploy Data Explorer Dashboard with different CPU and Memory configurations follow the below steps:

1) Delete the existing default **DashboardWithJupyterHub** Custom Request.

![](https://github.com/rhm-samples/data-explorer-operator/raw/main/_images/04.png)
![](https://github.com/rhm-samples/data-explorer-operator/raw/main/_images/05.PNG)

2) Create Data Explorer Dashboard with custom CPU and Memory.

![](https://github.com/rhm-samples/data-explorer-operator/raw/main/_images/06.PNG)
![](https://github.com/rhm-samples/data-explorer-operator/raw/main/_images/07.PNG)
![](https://github.com/rhm-samples/data-explorer-operator/raw/main/_images/08.PNG)


***
## How to Access Dashboard

To access the Dashboard , follow these steps:

![](https://github.com/rhm-samples/data-explorer-operator/raw/main/_images/01.png)
![](https://github.com/rhm-samples/data-explorer-operator/raw/main/_images/02.png)
![](https://github.com/rhm-samples/data-explorer-operator/raw/main/_images/03.png)
***
