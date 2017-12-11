# How to configure AWS CLI

To configure a specific user profile

```
$ aws configure --profile user2
```

To configure default profile

```
$ aws configure
```

List of regions strings can be found here:

http://docs.aws.amazon.com/general/latest/gr/rande.html#awsconfig_region

# How Load Balance Tomcat / Tomee with AWS ELB

The following setup was used with two Tomee instances behind an AWS ELB that terminated the SSL connection at the ELB and communicated to the Tomee instances on port 80.  

```
        <Connector
                port="80"
                protocol="HTTP/1.1"
                proxyPort="443"
                scheme="https"
                secure="true"
                proxyName="stage.momentz.net"
                connectionTimeout="20000"
                URIEncoding="UTF-8"
                redirectPort="8443"
        />
```
# Publish from the Browser with JavaScript to an AWS SNS
The following sample code publishes a message to an AWS SNS by using the AWS JavaScript SNS API

```Javascript
AWS.config.update({
  accessKeyId: "XX",
  secretAccessKey: "XXX",
  region: 'us-east-1'
});

var payload = {
  "action": "sendSMS",
  "from": ""xxx@yyy.com"",
  "to": [
    "xxx@yyy.com",
    "xxx@yyy.com"
  ],
  "mobileNo": "+441234567890",
  "subject": "Hello from AWS Lambda!!!",
  "body": "Testing with SMS"
};

payload = JSON.stringify(payload);

sns.publish({
    Message: payload,
    TargetArn: "arn:aws:sns:us-east-1:172893049:sendSMS"
  }, function(err, data) {
    if (err) {
      console.log(err.stack);
      return;
    }

   console.log('push sent');
    console.log(data);
  });
```