# Introduction

![](https://lh3.googleusercontent.com/1xBORunH_xvVz9dN31jJH9rl7tomgvXkUiYv--PUx5tUDN4O6djJF7xplGCDeHGhrPp86nIQwXUgVmohEKg-QArXORnkymig4PI7BxCRDD43HcN7_F71bThYDuAckESsXYgyC-9cU-RAwBc_1BdXyNJuO6ptW-hoE1pg3LxBEpiecQKZ57xkCYPxOaONY_MGu-yxs25T4o5fx0NWJNaQoWHZEFGOpF4Y5q1EkANO1jx-fwC8QnkE4JHaP8E0zwdZOu5mhplTlraIoL0URw-P1F2MBfIczL0ZHSnJUnwLluzGxH1t4HJMqHZIX_o4PYT14VFvrMh1mOoS9R-M9hNRc8xVAjz0dw0OPf_dc-BtS8OyXNzyUC7lQCymeW-RWJePQIdOMY1t8v3W9jsh529KSEt_Cd1G3bDr0mtBnlT5RHqQO0Tqe4IgIYVX4w53oW74jYZrybUioQPjBHsLiU-tpcPrS0uyG_AIO23OQGc2WnWEhLi2XPLhMgPbwfth1ZQCz--T_lNvA8lLn7k5NkDbSp3sJ7AtqpAhcoGc4-cAl-2qqwV8udxKMixxtCnUvqh4d-ZyxvqQYt7mdLpDt_3cp1AVA_wBoj9vkud_k5MKGhVcXLsXzB-BvhOB=w1236-h414-no)

The system architecture is shown in the figure above. We use Raspberry Pi & DHT22 as sensor device to send readings to AWS Gateway, then each reading will be sent to AWS DynamoDB to be saved as an item in a table, and simultaneously trigger an AWS Lambda function to exam the reading and send out warning alert when the reading exceed expected range.

# AWS API Gateway

to be continued...

# AWS DynamoDB

to be continued...

# AWS Lambda

https://github.com/danlwo/Temperature-Humidity-Sensor---Raspberry-Pi-DHT-22-and-AWS-Serverless-Architecture-Backend/blob/master/sensorReadingAlarm
