There are three usage reports that can be generated from AWS.

* api gateway
* lambda
* cognito

Reports that are missing but might be able to grab info from else where.

* Open search
* Keyspaces

Energy and carbon costs of transferring data between internal aws systems like consuming key spaces tables from lambda.

At the most general level api gateway is conduit to measure carbon based on gigabits transfered out.

* USE1-DataTransfer-Out-Bytes

The bytes transferred out can be converted to gigabytes than multiplied by known conversion scales for energy and carbon. The truth probably lies somewhere between the conservative and unconservative conversion factors.

* https://ismaelvelasco.dev/emissions-in-1gb

We can also use the size of the incoming http request for the same purpose.

* USE1-ApiGatewayHttpSize

Average amount of carbon per request/call can be calculated by dividing by the number of requests/calls per day/hour/month/year etc.

* USE1-ApiGatewayHttpRequest

The other important metric would probably be the duration and memory usage of a lambda. KPI of importance here appear at first glance to be.

* DataTransfer-In-Bytes
* DataTransfer-Out-Bytes
* C3DataTransfer-In-Bytes
* C3DataTransfer-Out-Bytes

C3 = The amount of data transferred into Amazon Lambda from Amazon EC2 within the same AWS Region

I think this is what c3 means from I was able to inturpret from the s3 billing and usage description.

https://docs.aws.amazon.com/AmazonS3/latest/userguide/aws-usage-report-understand.html

Explains usage reports KPI for data transfer

https://docs.aws.amazon.com/cur/latest/userguide/cur-data-transfers-charges.html

* Lambda-GB-Second

Published Mar 23 2020. AWS Lambda measures your usage time with a metric called GB-second. Every month you are given 1M free requests, and 400.000 GB-seconds. GB-seconds are the number of seconds your function runs for, multiplied by the amount of RAM memory consumed.