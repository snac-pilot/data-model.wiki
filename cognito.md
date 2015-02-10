Amazon Cognito is a hosted identity access and management service.  Integrating with [OpenID Connect](http://openid.net/connect/) compatible identity providers such as [Google+](https://developers.google.com/+/api/oauth), [Facebook](https://developers.facebook.com/docs/facebook-login/v2.2), and most major "social logins" -- Cognito provides an security token service that can grant the javascript running on the users' browser access to any services inside of an AWS account.  This means the front end system can connect directly to services such as [SNS](http://aws.amazon.com/sns/), [SQS](http://aws.amazon.com/sqs/), [S3](http://aws.amazon.com/s3/), databases -- indeed just about [any AWS service](http://docs.aws.amazon.com/AWSJavaScriptSDK/latest/index.html).

In addition to access and accounting features, Cognito provides a mechanism to sync [HTML local storage](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API/Using_the_Web_Storage_API) between all of a user's browsers.  This will allow a user to start editing a record at home, and have their changes sync to their computer at work.

The Cognito Sync store is a key/value that can store up to 1MB per key/value.  It can sync up to 20MB total.  We can write to our user's cognito sync datasets.

## Demo

https://github.com/snac-pilot/cognito-demo

### Amazon Cognito Sync Manager for JavaScript 
 * http://aws.amazon.com/cognito
 * https://github.com/aws/amazon-cognito-js
 * https://aws.amazon.com/blogs/aws/cognito-update-sync-store-access-improved-console-more/

### AWS SDK for JavaScript in the browser and Node.js
 * https://github.com/aws/aws-sdk-js
 * https://www.youtube.com/watch?feature=player_detailpage&v=fpaEA6FM8K0#t=1510

see also [[events]]