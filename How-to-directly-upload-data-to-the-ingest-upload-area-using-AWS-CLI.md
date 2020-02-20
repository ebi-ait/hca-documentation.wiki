## Prerequisites

### AWS CLI
The user must have the AWS CLI tool installed on their system. I guide for how to install it can be found here:

Linux/Mac users:
https://docs.aws.amazon.com/cli/latest/userguide/install-bundle.html#install-bundle-other

Windows users:
https://docs.aws.amazon.com/cli/latest/userguide/install-windows.html

#### Configure an aws profile with HCA authenticated access keys

Once the AWS CLI is installed we need to configure access keys in order to authorise uploads to the s3 bucket. You  should have been provided with an `Access key ID` and a `Secret access key` to allow this.

In your terminal type the command:
```
aws configure --profile hca_upload
```

When prompted enter your Access Key ID, Secret Access Key, your [preferred amazon region](https://docs.aws.amazon.com/general/latest/gr/rande.html) e.g. `us-east-1` and output format

```
AWS Access Key ID [None]: <insert provided Access key ID here>
AWS Secret Access Key [None]: <insert provided Secret Access Key here>
Default region name [None]: <preferred region>
Default output format [None]: text
```
For example:
```
$ aws configure --profile hca_upload
AWS Access Key ID [None]: AKIAI44QH8DHBEXAMPLE
AWS Secret Access Key [None]: je7MtGbClwBF/2Zp9Utk/h3yCo8nvbEXAMPLEKEY
Default region name [None]: us-east-1
Default output format [None]: text
```

For full documentation on how to configure the aws cli see: [Configuring the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html)

### s3 url credentials

The user must also have an `s3` url, i.e. an address for the upload location that starts with `s3://`. 

This address is unique to your dataset and will be inserted into the command below. 

If you do not have this url please contact wrangler-team@data.humancellatlas.org.

## Uploading the files to the s3 bucket

1. Change directory to the location where the files you want to upload are located
2. Run
```
aws s3 cp ./ s3://<insert your credentials here>/ --recursive --profile hca_upload
```

This command copies the entire contents of the current directory to the s3 bucket

To list the contents of the bucket you can run
```
aws s3 ls s3://<insert your credentials here>/ --profile hca_upload
```
Once you have completed all uploads for your project please let us know.

For troubleshooting and more information on how to interact with s3 buckets using the AWS CLI see: https://docs.aws.amazon.com/cli/latest/userguide/cli-services-s3.html

If you get stuck at any stage, don't hesitate to contact wrangler-team@data.humancellatlas.org