# Introduction

![](https://lh3.googleusercontent.com/1xBORunH_xvVz9dN31jJH9rl7tomgvXkUiYv--PUx5tUDN4O6djJF7xplGCDeHGhrPp86nIQwXUgVmohEKg-QArXORnkymig4PI7BxCRDD43HcN7_F71bThYDuAckESsXYgyC-9cU-RAwBc_1BdXyNJuO6ptW-hoE1pg3LxBEpiecQKZ57xkCYPxOaONY_MGu-yxs25T4o5fx0NWJNaQoWHZEFGOpF4Y5q1EkANO1jx-fwC8QnkE4JHaP8E0zwdZOu5mhplTlraIoL0URw-P1F2MBfIczL0ZHSnJUnwLluzGxH1t4HJMqHZIX_o4PYT14VFvrMh1mOoS9R-M9hNRc8xVAjz0dw0OPf_dc-BtS8OyXNzyUC7lQCymeW-RWJePQIdOMY1t8v3W9jsh529KSEt_Cd1G3bDr0mtBnlT5RHqQO0Tqe4IgIYVX4w53oW74jYZrybUioQPjBHsLiU-tpcPrS0uyG_AIO23OQGc2WnWEhLi2XPLhMgPbwfth1ZQCz--T_lNvA8lLn7k5NkDbSp3sJ7AtqpAhcoGc4-cAl-2qqwV8udxKMixxtCnUvqh4d-ZyxvqQYt7mdLpDt_3cp1AVA_wBoj9vkud_k5MKGhVcXLsXzB-BvhOB=w1236-h414-no)

The system architecture is shown in the figure above. We use Raspberry Pi & DHT22 as sensor device to send readings to AWS Gateway, then each reading will be sent to AWS DynamoDB to be saved as an item in a table, and simultaneously trigger an AWS Lambda function to exam the reading and send out warning alert when the reading exceed expected range.

# AWS DynamoDB

First we need to create a table to store readings. Each table must have a partition key. If two items have the same value in the attribute which is selected as partition key, the later one will overwrite the previous one. To avoid readings being overwritten, we'll give each reading a uniq UUID by using a trick in API Gateway, here we just fill in the partition key space with "UUID", and add "Moment" as sort key (or whichever attribute you want).

![](https://lh3.googleusercontent.com/PTBTS3JwT17h4ajhhiaN4Jyw66TTwltuASUi5tlPdSldJKeP3rNc7m9PZpAg7616n1MGeY6iHgOZWou1gjveezxZPztCqlbF-iuRBgEUT0uTIwDs2lIKhtPtRC7e2r3HoJCzEz6drVOkW-YaLOgaQk_CHCRSdRs_Q18FI6CYtQ3oaRpMpCXwwd_sA0bVkzbFnYTmAmWOwDdRRW9T-64Xazcxg7v4BPPNg4BgqvHfHN-PGmRGRDp-VEFsIFAO5MJIZ5Adt9ul9_gBgzgLsGtx0dca43x0_3C25CvCXVyk2vdKF9D2WM6xrfE4wU-VKN4Nr0jA5N0pikVDixB7JHonStuN44xXZDCUZkPAEQbnjujFtL5qLoajUBFIesIskN7vERgzdUI6NUK3zv3eoi4wdLQMHtBGdlQoNJdA4EreN21eq0YAV-OebTLAuxfeONRo5VVPoZsmWNH-fc5xraD0aFaf2w6-1puGvMLyGCSTOGtAVCcEMv1In2vaIZu3f5AdQFY6O17P0M1jrExPfFmOn6fZDLeheJgVGuzg3tLBoIvNEnMsuT0M-6PYo-Mtr_H3aasRi-fTZmSKzoQSjVwHUA7LmHUJ-FetBPNc3eo3k7cZnVQgrCt3hlmU=w1212-h652-no)

Keep in mind that DynamoDB reserved some words for its own use, you can NOT choose these words as names of attributes. Please refer here for the reserved list and details: 

http://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ReservedWords.html

If you have a lot of sensor device or you're going to query it a lot, you might need to adjust Write/Read capacity to ensure expected performance. 

to be continued...

# AWS API Gateway

## Create API

Body Mapping Templates:

https://github.com/danlwo/Temperature-Humidity-Sensor---Raspberry-Pi-DHT-22-and-AWS-Serverless-Architecture-Backend/blob/master/API_Body_Mapping_Templates


## Deploy API & use API

to be continued...

# AWS Lambda

Lambda is a tool to execute functions, which suits our need for a alarm that warm us when there's reading exceeding expected range.

Create a Lambda function, choose Blank Function. Set a trigger by choosing the DynamoDB table we just created, and don't forget to enable it.

![](https://lh3.googleusercontent.com/HMFaGu7Bd7eiy6We9JtQCufZ8kT5S1aZkdwRXayp5nlLEQQ2sg27Vs2n_3r8PXQ2SgHj5jCmfaeRa9w8ZDW-1sqjGfud_X1PeyMS_YU9y6tXN1FwU79PgUm78quON8JWCm7p2qxQTlPWonl3Lpi4m7_XkavG6gkLa1mmmN8Rxem8Y0fRkyDBEAiRvW3HzmoxsY4ywNle4XL-kwdK6udz4gJk6Xj8bRMmotBmV-aVFktiguFZMDkMQ7IX_GnDkC8x1RLzgRhjt7ErLn_CyYx0H8OflAbR77K6jgwX2GPgi2v04Wz7A7tYBvLS_WqZxYJdwUN_S15qgfAMP9a_y6N5IfhFoeTi8UrmzFlNm8vJF0YDpmeCJUXD5ZfiTZoclxwVM6mb8qtJhrOizWc-HosPq5TPWbTquMZnTMROnu7R4fEWzRnLR0iSDrQ4VKQrex3Vig7PC_ksymEx2dW_kjUPbllH9JGL2OHbZG1PTWqFoB20SRDU3JKt0E9YBJ0l_Re4Qto_eEuYyLxKrV8u33B1yiMYs7P_HpOpZJIQvBxxLkNujhc7dXDJAZ2CUyrnQMaAMladPrbm6R6XBsGQhrL154RFzMwjpSNh5aXfkU9p7qXgTQgthiJQj45N=w967-h594-no)

Now you can write the function you want to run when DynamoDB receives a reading. 

Here's a example that will send out alert email when there's reading exceeding expected range (python 2.7): 

https://github.com/danlwo/Temperature-Humidity-Sensor---Raspberry-Pi-DHT-22-and-AWS-Serverless-Architecture-Backend/blob/master/sensorReadingAlarm.py