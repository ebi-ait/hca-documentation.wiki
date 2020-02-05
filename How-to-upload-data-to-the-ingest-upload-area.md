## Prerequisites

### AWS CLI
The user must have the AWS CLI tool installed on their system. I guide for how to install it can be found here:

Linux/Mac users:
https://docs.aws.amazon.com/cli/latest/userguide/install-bundle.html#install-bundle-other

Windows users:
https://docs.aws.amazon.com/cli/latest/userguide/install-windows.html

### s3 url
The user must also have an `s3` url, i.e. an address for the upload location that starts with `s3://`. 

This address is unique to your dataset and will be inserted into the command below. 

If you do not have this url please contact wrangler-team@data.humancellatlas.org.

## Step-by-step

1. Change directory to the location where the files you want to upload are located
2. Run
```
aws s3 cp ./ s3://<insert your credentials here>/ --recursive --no-sign-request
```

This command copies the entire contents of the current directory to the s3 bucket

To list the contents of the bucket you can run
```
aws s3 ls s3://<insert your credentials here>/ --no-sign-request
```

For troubleshooting and more information on how to interact with s3 buckets using the AWS CLI see: https://docs.aws.amazon.com/cli/latest/userguide/cli-services-s3.html

If you get stuck at any stage, don't hesitate to contact wrangler-team@data.humancellatlas.org