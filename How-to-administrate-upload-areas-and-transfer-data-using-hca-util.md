# Why this document?
`hca-util` is a command line based tool that assists with data upload to the HCA. This guide outlines how to do the following steps using the `hca-util` tool.
* Create a new upload area where a contributor can upload their data
* Data transfer (sync) from a contributor's upload area to an ingest production s3 bucket

There are two types of users

* **Administrators** who can create upload areas, list them and delete them and
* **Users** who can upload files to areas given to them by administrators.

Administrators can also do everything a user can do.

This document is a **guide for administrators**. If you are a user or an administrator who wants to perform user actions please see [[How to upload data to an upload area using hca util]].

# Prerequisites
To be able to use `hca-util` you will need:

1. Python3 installed on your computer
1. Basic knowledge of how to navigate the command line and run commands in a terminal, e.g. `cd`, `ls`, `pwd`
1. Administrator credentials. You can get these by from [the aws secret `aws-access-keys`](https://console.aws.amazon.com/secretsmanager/home?region=us-east-1#/secret?name=hca%2Futil%2Faws-access-keys) or contacting a developer or an existing administrator. The credentials consist of:
    1. An AWS access key e.g. `AKIAI44QH8DHBEXAMPLE`
    1. An AWS secret key e.g. `je7MtGbClwBF/2Zp9Utk/h3yCo8nvbEXAMPLEKEY`. 

    Keep these credentials safe and do not pass them to anybody who should not have admin permissions. In particular, please take great care not to record them in any public place such as a public Github repository.

# Installation
Check that you have Python 3 installed by opening a terminal and running the following command:

```
which python3
```

It should return the location of your Python 3 installation e.g.

```
/path/to/bin/python3
```

If nothing is returned it means you do not have Python 3 installed. 

There are many tutorials online for installing python so please follow one that makes sense to you and suits your operating system or contact your system administrator for help. One example can be found here: https://realpython.com/installing-python/

Once you have installed Python 3, in your terminal run the following command to install `hca-util`

```
pip3 install hca-util
```

Once installed, you can see the available commands by typing the following command in your terminal. 

```shell script
hca-util -h
```

If this succeeds continue to the [configuration](#configuration) section.

Depending on your Python installation you may need to use `sudo` to install the tool in your system directory. If the above command gives a `Permission denied` error, try using the following command:

```
sudo pip3 install hca-util
```

You will then be prompted for your system password. If this succeeds continue to the [configuration](#configuration) section below.

### Installing `hca-util` in a virtual environment
If the above process fails we recommend creating a  [virtual environment](https://docs.python.org/3/tutorial/venv.html) to install the `hca-util` tool. 

To create an environment called `hca_util_env`, use the following commands:

```
cd /location/of/virtual/env
python3 -m venv hca_util_env
source hca_util_env/bin/activate
```

After running the `source` command you should see the name of the environment in brackets at the beginning of the terminal line i.e `(hca_util_env)` and you should be able to install and run the `hca-util` tool within this environment as follows:

```
pip3 install hca-util
```

You can now continue with configuring the tool.

# Configuration
The first time you use the tool it will need to be configured. The configuration creates an AWS profile called `hca-util` that will give you the appropriate permissions to upload to your upload area. 

To configure use the following command with the `AWS access key` and `AWS secret key` that you have obtained from another administrator.

```
hca-util config <YOUR ACCESS KEY> <YOUR SECRET KEY>
```

This would look something like:

```
$ hca-util config AKIAI44QH8DHBEXAMPLE je7MtGbClwBF/2Zp9Utk/h3yCo8nvbEXAMPLEKEY
Credentials saved.
Valid credentials
```

# Actions
The actions below are only available to administrators. However, as an administrator you will also often want to perform user actions, such as listing the contents of an upload area or download its files. For these actions, please read the [[How to upload data to an upload area using hca util]].

## Creating an upload area
One of your chief tasks as an administrator will be to create upload areas that you can pass on to users wish to upload data.

To create an upload area run the command
This will be default create an upload area with upload (u) and delete (x) permissions for the user (admin will always have full permissions).

```
$ hca-util create UPLOADAREANAME
Created upload area with UUID c31944a3-483f-47e7-862d-20085a539f51 and 
name UPLOADAREANAME
```
Replace UPLOADAREANAME with a name of your choice.

To create an upload area with different permissions run the command

```
$ hca-util create UPLOADAREANAME -p {u,ud,ux,udx}

-p {u,ud,ux,udx}   allowed actions (permissions) on new area. u for
                     upload, x for delete and d for download. Default is ux

Created upload area with UUID c31944a3-483f-47e7-862d-20085a539f51 and 
name UPLOADAREANAME
```

As you can see above, this returns a UUID for that user area. **The UUID is used to uniquely identifier the area and is the ID that you now need to send to the user.** The name is just for tracking purposes as different upload areas can have the same name.

**Please note:**

**The user will be able to upload, download and delete data from any area for which they know the UUID. UUIDs are impossible to guess, so as long as a particular area's UUID is not widely distributed it will be secure. However, it also means that if the user does pass that upload area UUID on to somebody else, that second user will also be able to upload/download/delete from that area as long as they also know the user access credentials.**

## List all upload areas
You may want to list all the HCA upload areas. To do this you can use a switch on the list command, as below:

```
$ hca-util list -b
03b929c3-5e63-440d-9ab8-d48e160fd28c/ ux  areatest1 
3cb83d50-2be9-4aad-a58f-a44970606f2c/ ux  yetanotherpkgjustinc 
c31944a3-483f-47e7-862d-20085a539f51/ ux  justincctest 
e91caaf0-9199-42c1-87cb-1ea5049309a7/ ux  UPLOADAREANAME 
4 items
```

As mentioned above ux refers to the permissions of the upload area for the user, which by default is upload (u) and delete (x).

_Note that within the system itself currently the only human-readable way to identify an area is through its name. As an administrator team, you may want to keep a spreadsheet of further details noting the purpose of different upload areas. A future iteration of `hca-util` may be able to keep additional details_

## Delete an upload area

**In order to avoid paying for vast amounts of upload areas, please make every effort to delete upload areas that are no longer required.** Upload areas which are created for the transfer of data from other public archives to an hca-util upload area should be deleted once all data files have been synced to ingest production and are shown as valid. Upload areas containing data from primary Contributors **should not** be deleted. This is to account for any possible problems during downstream DCP processing and also because Contributors sometimes come back to us to provide additional experiment files and it can be  easier for them to re-use the same upload area.

To delete an area, select it and then run the delete command. For example,

```
$ hca-util select c31944a3-483f-47e7-862d-20085a539f51
Selected c31944a3-483f-47e7-862d-20085a539f51

$ hca-util delete -d
Confirm delete c31944a3-483f-47e7-862d-20085a539f51/? Y/y to proceed: Y
Deleting...
c31944a3-483f-47e7-862d-20085a539f51/
```

You may want to confirm the upload area has been deleted. To do this you can use the list command, as below:

```
$ hca-util list -b
03b929c3-5e63-440d-9ab8-d48e160fd28c/ ux  areatest1 
3cb83d50-2be9-4aad-a58f-a44970606f2c/ ux  yetanotherpkgjustinc 
e91caaf0-9199-42c1-87cb-1ea5049309a7/ ux  UPLOADAREANAME 
3 items
```
For more information about the select command please see [[How to upload data to an upload area using hca util]]

**Please take great care when executing this command. No backups are being kept for upload areas so when it's gone, it's gone!**

## Sync data to the ingest s3 bucket

First you will need to select the appropriate upload area (using the uuid that you gave the contributor).
Then, you can transfer the data that a contributor uploaded from the selected upload area to the ingest UI upload area.

```
$ hca-util select <upload area uuid>
```

```
$ hca-util sync <path to ingest upload area uuid>
```

hca-util sync will overwrite any existing files already present in the hca-util upload area, it will not skip them. 

The format of <path to uuid> should be: s3://org-hca-data-archive-upload-_ENV_/_UUID_/