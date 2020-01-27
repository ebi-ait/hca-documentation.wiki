## Prerequisites

The user must have the AWS CLI tool installed on their system. I guide for how to install it can be found here:

Linux/Mac users:
https://docs.aws.amazon.com/cli/latest/userguide/install-bundle.html#install-bundle-other

Windows users:
https://docs.aws.amazon.com/cli/latest/userguide/install-windows.html

The user must also have an `s3` url, i.e. a string that starts with `s3://...` that will be inserted into the command below.

## Step-by-step

1. Change directory to the location where the files you want to upload are located
2. Run
```
aws s3 cp ./ s3://<insert your credentials here> --recursive --no-sign-request
```

This command copies the entire contents of the current directory to the s3 bucket

To list the contents of the bucket you can run
```
aws s3 ls s3://<insert your credentials here>
```

For troubleshooting and more information on how to interact with s3 buckets using the AWS CLI see: https://docs.aws.amazon.com/cli/latest/userguide/cli-services-s3.html