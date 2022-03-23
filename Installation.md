## Option 1 - AWS CloudShell (recommended)

1. From an AWS CloudShell session in us-east-1 run the following commands:
```
git clone https://github.com/hackerob/ServerlessC2.git
cd ServerlessC2
python3 CloudDeploy.py build <your-email-address-here>
```
2. This will take a little under 5 minutes, but ya you have time to grab a coffee or beer!

3. When the Python script finishes, it should print out the URL to your new Serverless C2 instance. Navigate to the URL and login with the credentials that have been sent to the email address you provided.

## Option 2 - Any System with Python
_Note: This deployment is not quite as easy and involves having high privileged AWS keys stored on your system._

1. Clone the repository:
```
git clone https://github.com/hackerob/ServerlessC2.git
```
2. Create AWS API keys with Administrator privileges (you may be realizing why this method isn't as recommended)

3. Place those AWS API keys in the CloudDeploy.py python script that is located inside the ServerlessC2 directory.

Change:
```
session = boto3.Session() 
```
to
```
session = boto3.Session(
    aws_access_key_id=ACCESS_KEY,
    aws_secret_access_key=SECRET_KEY
)
```
4. Deploy
```
python3 CloudDeploy.py build <your-email-address-here>
```


## CloudDeploy.py

```
Commands:
Setup new ServerlessC2                 - build jim@gmail.com
View Cloudformation config.js contents - config serverless-c2-deployment-1qa2ws3edf
List ServerlessC2 Instances            - list
View Cloudformation deployment status  - status
Delete ServerlessC2 Instance           - destroy serverless-c2-deployment-1qa2ws3edf
```