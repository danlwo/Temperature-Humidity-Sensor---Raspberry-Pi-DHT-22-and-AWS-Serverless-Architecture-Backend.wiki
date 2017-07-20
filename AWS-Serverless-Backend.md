# Introduction

![](https://lh3.googleusercontent.com/1xBORunH_xvVz9dN31jJH9rl7tomgvXkUiYv--PUx5tUDN4O6djJF7xplGCDeHGhrPp86nIQwXUgVmohEKg-QArXORnkymig4PI7BxCRDD43HcN7_F71bThYDuAckESsXYgyC-9cU-RAwBc_1BdXyNJuO6ptW-hoE1pg3LxBEpiecQKZ57xkCYPxOaONY_MGu-yxs25T4o5fx0NWJNaQoWHZEFGOpF4Y5q1EkANO1jx-fwC8QnkE4JHaP8E0zwdZOu5mhplTlraIoL0URw-P1F2MBfIczL0ZHSnJUnwLluzGxH1t4HJMqHZIX_o4PYT14VFvrMh1mOoS9R-M9hNRc8xVAjz0dw0OPf_dc-BtS8OyXNzyUC7lQCymeW-RWJePQIdOMY1t8v3W9jsh529KSEt_Cd1G3bDr0mtBnlT5RHqQO0Tqe4IgIYVX4w53oW74jYZrybUioQPjBHsLiU-tpcPrS0uyG_AIO23OQGc2WnWEhLi2XPLhMgPbwfth1ZQCz--T_lNvA8lLn7k5NkDbSp3sJ7AtqpAhcoGc4-cAl-2qqwV8udxKMixxtCnUvqh4d-ZyxvqQYt7mdLpDt_3cp1AVA_wBoj9vkud_k5MKGhVcXLsXzB-BvhOB=w1236-h414-no)

The system architecture is shown in the figure above. We use Raspberry Pi & DHT22 as sensor device to send readings to AWS Gateway, then each reading will be sent to AWS DynamoDB to be saved as an item in a table, and simultaneously trigger an AWS Lambda function to exam the reading and send out warning alert when the reading exceed expected range.

If you have a lot of sensor device or you're going to query it a lot, you might need to adjust Write/Read capacity to ensure expected performance. 

# AWS DynamoDB

First we need to create a table to store readings. Each table must have a partition key. If two items have the same value in the attribute which is selected as partition key, the later one will overwrite the previous one. To avoid readings being overwritten, we'll give each reading a uniq UUID by using a trick in API Gateway, here we just fill in the partition key space with "UUID", and add "Moment" as sort key (or whichever attribute you want).

![](https://lh3.googleusercontent.com/PTBTS3JwT17h4ajhhiaN4Jyw66TTwltuASUi5tlPdSldJKeP3rNc7m9PZpAg7616n1MGeY6iHgOZWou1gjveezxZPztCqlbF-iuRBgEUT0uTIwDs2lIKhtPtRC7e2r3HoJCzEz6drVOkW-YaLOgaQk_CHCRSdRs_Q18FI6CYtQ3oaRpMpCXwwd_sA0bVkzbFnYTmAmWOwDdRRW9T-64Xazcxg7v4BPPNg4BgqvHfHN-PGmRGRDp-VEFsIFAO5MJIZ5Adt9ul9_gBgzgLsGtx0dca43x0_3C25CvCXVyk2vdKF9D2WM6xrfE4wU-VKN4Nr0jA5N0pikVDixB7JHonStuN44xXZDCUZkPAEQbnjujFtL5qLoajUBFIesIskN7vERgzdUI6NUK3zv3eoi4wdLQMHtBGdlQoNJdA4EreN21eq0YAV-OebTLAuxfeONRo5VVPoZsmWNH-fc5xraD0aFaf2w6-1puGvMLyGCSTOGtAVCcEMv1In2vaIZu3f5AdQFY6O17P0M1jrExPfFmOn6fZDLeheJgVGuzg3tLBoIvNEnMsuT0M-6PYo-Mtr_H3aasRi-fTZmSKzoQSjVwHUA7LmHUJ-FetBPNc3eo3k7cZnVQgrCt3hlmU=w1212-h652-no)

Keep in mind that DynamoDB reserved some words for its own use, you can NOT choose these words as names of attributes. Please refer here for the reserved list and details: http://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ReservedWords.html

to be continued...

# AWS API Gateway

to be continued...

# AWS Lambda

https://github.com/danlwo/Temperature-Humidity-Sensor---Raspberry-Pi-DHT-22-and-AWS-Serverless-Architecture-Backend/blob/master/sensorReadingAlarm
