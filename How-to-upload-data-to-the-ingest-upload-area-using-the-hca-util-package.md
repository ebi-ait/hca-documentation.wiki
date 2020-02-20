## Prerequisites

### hca-util

The hca-util is a command line based tool that assists with data upload to HCA DCP upload areas. To be able to use hca-util you will need:

* Python3 installed on your computer
* a unique folder identifier that identifies your personal upload area. This should be kept secure and not shared with others outside your research group. e.g. `72ca5e3f-dacf-427a-a8a4-ecf15789006d`. 
* a pair of access keys e.g. `AKIAI44QH8DHBEXAMPLE` & `je7MtGbClwBF/2Zp9Utk/h3yCo8nvbEXAMPLEKEY`

If you don't have this information, please email wrangler-team@data.humancellatlas.org to obtain these credentials.

#### Installation

Check that you have python3 installed by entering the following in your terminal
```
which python3
```
It should return the location of your python installation e.g.
```
/path/to/bin/python3
```
If you don't have python3, please install. https://realpython.com/installing-python/

In your terminal run the following command to install `hca-util`

```
pip3 install hca-util
```

#### Configuration

Once installed start the tool by typing the following in your terminal. If you are ready to upload files now it is best to change to the directory where you have saved all the files you want to upload.
```
hca-util
```
This starts up an interactive session where you will be able to configure the tool and upload files to hca upload area. The first time you use the tool it should warn you that it needs to be configured:
```
bash$ hca-util 
Profile 'hca-util' not found
See `help config` for help to configure your credentials
Type ? to list commands
hca>
```
To configure use the following command
```
config <YOUR ACCESS KEY> <YOUR SECRET KEY>
```
This would look something like:
```
hca> config AKIAI44QH8DHBEXAMPLE je7MtGbClwBF/2Zp9Utk/h3yCo8nvbEXAMPLEKEY
Credentials saved.
hca>
```
#### Selecting your folder

Once configured, you need to select your upload area using the folder identifier you have been provided.
```
hca> select <YOUR FOLDER IDENTIFIER>
```
For example:
```
hca> select 72ca5e3f-dacf-427a-a8a4-ecf15789006d
Selected 72ca5e3f-dacf-427a-a8a4-ecf15789006d
```
To list the folder you have selected use the `dir` command
```
hca> dir
72ca5e3f-dacf-427a-a8a4-ecf15789006d/
```

#### Uploading files

Once your folder is selected you can use the `upload` command upload the files related to your project into the folder. Files can be specified as a space delimited list of strings that specify the path of each file or all files from a directory can be uploaded by typing `.`. If files have spaces they must be enclosed in quotes. 

Upload a single file
```
hca> upload /path/to/file/sample1_R1.fastq.gz
Uploading...
/path/to/file/sample1_R1.fastq.gz 2845965046 / 2845965046.0  (100.00%)Done.
```

Upload all files in current working directory
```
hca> upload .
Uploading...
sample1_R1.fastq.gz  2845965046 / 2845965046.0  (100.00%)Done.
```

To check if all the files you expected to upload are present in your upload area use the `list` command

```
hca> list 72ca5e3f-dacf-427a-a8a4-ecf15789006d
72ca5e3f-dacf-427a-a8a4-ecf15789006d/sample1_R1.fastq.gz
```

#### Deleting files

To delete files from your upload area use the `delete` command.

```
delete sample1_R1.fastq.gz
Deleting...
Deleting 72ca5e3f-dacf-427a-a8a4-ecf15789006d/sample1_R1.fastq.gz
```

#### Help!

If you have any issues with uploading files or using the hca-util tool, please email wrangler-team@data.humancellatlas.org.

Source code on github here: https://github.com/ebi-ait/hca-util