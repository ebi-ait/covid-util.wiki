`covid-util` is a command line based tool that assists with data upload to AWS upload areas. There are two types of users

* **Administrators** who can perform all commands including creating, listing and deleting upload areas
* **Users** who can upload files to areas given to them by administrators.

This document is a guide for administrators. If you are a user please instead read the [[covid-util user guide]].

## Prerequisites
To be able to use `covid-util` you will need:

1. Python3 installed on your computer
1. Basic knowledge of how to navigate the command line and run commands in a terminal, e.g. `cd`, `ls`, `pwd`
1. Administrator credentials. You can get these by contacting an existing administrator. The credentials consist of:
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

Once you have installed Python 3, in your terminal run the following command to install `covid-util`

```
pip3 install covid-util
```

Once installed, you can see the available commands by typing the following command in your terminal. 

```shell script
covid-util -h
```

If this succeeds continue to the [configuration](#configuration) section.

Depending on your Python installation you may need to use `sudo` to install the tool in your system directory. If the above command gives a `Permission denied` error, try using the following command:

```
sudo pip3 install covid-util
```

You will then be prompted for your system password. If this succeeds continue to the [configuration](#configuration) section below.

### Installing `covid-util` in a virtual environment
If the above process fails we recommend creating a  [virtual environment](https://docs.python.org/3/tutorial/venv.html) to install the `covid-util` tool. 

To create an environment called `covid_util_env`, use the following commands:

```
cd /location/of/virtual/env
python3 -m venv covid_util_env
source covid_util_env/bin/activate
```

After running the `source` command you should see the name of the environment in brackets at the beginning of the terminal line i.e `(covid_util_env)` and you should be able to install and run the `covid-util` tool within this environment as follows:

```
pip3 install covid-util
```

You can now continue with configuring the tool.

## Configuration

The first time you use the tool it will need to be configured. By default, the configuration creates an AWS profile called `covid-util` that will give you permissions to use the various functions of the tool. The type of keys the tool is configured with determines permissions available, i.e. `user` or `administrator`.

To configure use the following command with the `AWS access key` and `AWS secret key` that you have obtained from another administrator.

```
covid-util config <YOUR ACCESS KEY> <YOUR SECRET KEY>
```

This would look something like:

```
$ covid-util config AKIAI44QH8DHBEXAMPLE je7MtGbClwBF/2Zp9Utk/h3yCo8nvbEXAMPLEKEY
Credentials saved.
Valid credentials
```

### Configuring a custom named profile

If you would like to control the name of the profile that is created during configuration, the flag `--profile` needs to be supplied while configuring.

For example the following command would create a profile called `admin`:

```
$ covid-util config AKIAI44QH8DHBEXAMPLE je7MtGbClwBF/2Zp9Utk/h3yCo8nvbEXAMPLE
KEY --profile admin
Credentials saved.
Valid credentials
```

In subsequent commands, this profile would need to be specified explicitly, as by default the tool looks only for the default profile, `covid-util`.

```
$ covid-util list -b
Profile 'covid-util' not found

$ covid-util list -b --profile admin
03b929c3-5e63-440d-9ab8-d48e160fd28c/ ux  muris-dataset-area 
3cb83d50-2be9-4aad-a58f-a44970606f2c/ ux  rocket-lab-area
c31944a3-483f-47e7-862d-20085a539f51/ ux  UPLOAD_AREA_NAME
e91caaf0-9199-42c1-87cb-1ea5049309a7/ ux  pi-micklem-area
4 items
```

This functionality is most useful in testing when an administrator wants to act as both a regular `user` and `administrator` within the same session.

All currently configured AWS profiles can be viewed in your AWS config file which is usually saved at

`~/.aws/config`

## Actions

### Create an upload area (administrators only)

One of your main tasks as an administrator will be to create upload areas that you can provide to users who wish to upload data.

To create an upload area run the `create` command replacing UPLOAD_AREA_NAME with a name that will help you remember the purpose of the area. This will create an upload area with upload (`u`) and file deletion (`x`) permissions for the user by default. You can also give a user download permissions by using the `d` flag. Administrators have full permissions for all areas that are created.

```
covid-util create UPLOAD_AREA_NAME
```

This will look something like this:

```
$ covid-util create UPLOAD_AREA_NAME
Created upload area with UUID c31944a3-483f-47e7-862d-20085a539f51 and 
name UPLOAD_AREA_NAME
```

To create an upload area with different permissions, you specify the `-p` flag as follows:

```
covid-util create UPLOAD_AREA_NAME -p {ux,udx}

-p {ux,udx}   allowed actions (permissions) on new area. u for
                     upload, x for delete and d for download. Default is ux
```

This would look like this:

```
$ covid-util create UPLOAD_AREA_NAME -p udx
Created upload area with UUID c31944a3-483f-47e7-862d-20085a539f51 and 
name UPLOAD_AREA_NAME
```

As you can see above, this returns a UUID for that user upload area. **The UUID is used to uniquely identify the area and is the ID that you now need to send to the user.** The upload area name is a human readable label for tracking purposes only and cannot be used within the tool. 

**Please note:**

**Depending on the permissions set up for a particular upload area, any user will be able to upload, download and delete data from any area for which they know the UUID. UUIDs are impossible to guess, so as long as a particular area's UUID is not widely distributed it will be secure. It also means that if the user does pass that upload area UUID on to somebody else, that second user will also be able to upload/download/delete from that area as long as they also know the user access credentials.**

### Listing files and created upload areas

Both users and administrators can view the contents of a selected upload area using the `list` command. This can be done as follows:

```
$ covid-util select c31944a3-483f-47e7-862d-20085a539f51
Selected c31944a3-483f-47e7-862d-20085a539f51
$ covid-util list 
c31944a3-483f-47e7-862d-20085a539f51/sample1_R1.fastq.gz
c31944a3-483f-47e7-862d-20085a539f51/sample1_R2.fastq.gz
c31944a3-483f-47e7-862d-20085a539f51/sample2_R1.fastq.gz
c31944a3-483f-47e7-862d-20085a539f51/sample2_R2.fastq.gz
c31944a3-483f-47e7-862d-20085a539f51/dissociation protocol.pdf
c31944a3-483f-47e7-862d-20085a539f51/enrichment protocol.pdf
```

As an administrator, you can list all the covid upload areas. To do this use the `list` command with the `-b` flag, as below:

```
$ covid-util list -b
03b929c3-5e63-440d-9ab8-d48e160fd28c/ ux  muris-dataset-area 
3cb83d50-2be9-4aad-a58f-a44970606f2c/ ux  rocket-lab-area
c31944a3-483f-47e7-862d-20085a539f51/ ux  UPLOAD_AREA_NAME
e91caaf0-9199-42c1-87cb-1ea5049309a7/ ux  pi-micklem-area
4 items
```

The second column in the output refers to what permissions all users have for that upload area. As mentioned above `ux` refers to upload (`u`) and file deletion (`x`) permissions.

_Tip: the only human-readable way to identify an area is through its name. As an administrator team, you may want to keep a spreadsheet of further details noting the purpose of different upload areas._

### Deleting files and upload areas

Both administrators and users can delete files from an upload area. For a user to perform file deletions the upload area must have been created with `x` user permissions. Be careful and confident when performing deletions as there are no backups of uploaded data, making retrieval after deletion impossible.

To delete individual files within a selected upload area use the following commands:

```
covid-util select c31944a3-483f-47e7-862d-20085a539f51/
Selected c31944a3-483f-47e7-862d-20085a539f51/
covid-util delete -f sample1_R1.fastq.gz
Deleting...
Deleting c31944a3-483f-47e7-862d-20085a539f51//sample1_R1.fastq.gz  Done.
```

To delete all files within the selected area, specify the `-a` command as follows:

```
covid-util delete -a
Deleting...
c31944a3-483f-47e7-862d-20085a539f51/sample1_R2.fastq.gz
c31944a3-483f-47e7-862d-20085a539f51/sample2_R1.fastq.gz
c31944a3-483f-47e7-862d-20085a539f51/sample2_R2.fastq.gz
c31944a3-483f-47e7-862d-20085a539f51/dissociation protocol.pdf
c31944a3-483f-47e7-862d-20085a539f51/enrichment protocol.pdf
```

Administrators have the additional ability to delete an entire upload area, along with all its contents.

**Please take great care when deleting an entire upload area. No backups are being kept for upload areas so when it's gone, it's gone!**

To delete an area, select it, then run the `delete` command with the `-d` flag. 

For example,

```
$ covid-util select c31944a3-483f-47e7-862d-20085a539f51
Selected c31944a3-483f-47e7-862d-20085a539f51

$ covid-util delete -d
Confirm delete c31944a3-483f-47e7-862d-20085a539f51/? Y/y to proceed: Y
Deleting...
c31944a3-483f-47e7-862d-20085a539f51/
```

You may want to confirm the upload area has been deleted. To do this you can use the `list` command with `-b` flag, as below:

```
$ covid-util list -b
03b929c3-5e63-440d-9ab8-d48e160fd28c/ ux  muris-dataset-area 
3cb83d50-2be9-4aad-a58f-a44970606f2c/ ux  rocket-lab-area
e91caaf0-9199-42c1-87cb-1ea5049309a7/ ux  pi-micklem-area
3 items
```

**Please make every effort to delete upload areas that are no longer required.** 

This is so that 
1. it's easier to see which areas are actually in use and 
1. to reduce storage costs 

Hence, this is particularly important for upload areas that contain a large amount of data.

### Downloading files

Administrators can download files from a selected upload area using the `download` command. Users are able to download from upload areas that were created with download permissions, i.e. with `d` specified.

To download a single file or a list of specified files from a selected area, use the `download` command with the `-f` flag. You may wish to list all files first to specify file names. It would look something like this:

```
$ covid-util select 03b929c3-5e63-440d-9ab8-d48e160fd28c
Selected 03b929c3-5e63-440d-9ab8-d48e160fd28c
$ covid-util list 03b929c3-5e63-440d-9ab8-d48e160fd28c
03b929c3-5e63-440d-9ab8-d48e160fd28c
03b929c3-5e63-440d-9ab8-d48e160fd28c/sample1_R1.fastq.gz
03b929c3-5e63-440d-9ab8-d48e160fd28c/sample1_R2.fastq.gz
2 items
$ covid-util download -f sample1_R2.fastq.gz
Downloading...
03b929c3-5e63-440d-9ab8-d48e160fd28c/sample1_R2.fastq.gz  2845965046 / 2845965046  (100.00%)
```

To download all files in the selected area, use the `-a` flag with the `download` command. For example:

```
$ covid-util download -a
```


```
$ covid-util select 72ca5e3f-dacf-427a-a8a4-ecf15789006d
Selected 72ca5e3f-dacf-427a-a8a4-ecf15789006d
$ covid-util download -a
Downloading...
72ca5e3f-dacf-427a-a8a4-ecf15789006d/sample1_R1.fastq.gz  2845965046 / 2845965046  (100.00%)
72ca5e3f-dacf-427a-a8a4-ecf15789006d/some-other-file  11357 / 11357  (100.00%)
```
