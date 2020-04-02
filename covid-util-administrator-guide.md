`covid-util` is a command line based tool that assists with data upload to AWS upload areas. There are two types of users

* **Administrators** who can perform all commands including creating, listing and deleting upload areas
* **Users** who can upload files to areas given to them by administrators.

This document is a guide for administrators. If you are a user please instead read the [[covid-util user guide]].

# Prerequisites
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

# Configuration
The first time you use the tool it will need to be configured. The configuration creates an AWS profile called `covid-util` that will give you the appropriate permissions to upload to your upload area. 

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

# Commands
The commands below are only available to administrators. However, as an administrator you will also often want to perform user commands, such as listing the contents of an upload area or download its files. For these commands, please read the [[covid-util user guide]].

## Create an upload area
One of your chief tasks as an administrator will be to create upload areas that you can pass on to users who wish to upload data.

To create an upload area run the `create` command replacing UPLOAD_AREA_NAME with a name of your choice. This will create an upload area with upload (u) and delete (x) permissions for the user, by default (admin will always have full permissions).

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
covid-util create UPLOAD_AREA_NAME -p {u,ud,ux,udx}

-p {u,ud,ux,udx}   allowed actions (permissions) on new area. u for
                     upload, x for delete and d for download. Default is ux
```

This would look something like this:

```
$ covid-util create UPLOAD_AREA_NAME -p udx
Created upload area with UUID c31944a3-483f-47e7-862d-20085a539f51 and 
name UPLOAD_AREA_NAME
```

As you can see above, this returns a UUID for that user upload area. **The UUID is used to uniquely identify the area and is the ID that you now need to send to the user.** The name is just for tracking purposes as different upload areas can have the same name.

**Please note:**

**The user will be able to upload, and in some cases download and delete data from any area for which they know the UUID. UUIDs are impossible to guess, so as long as a particular area's UUID is not widely distributed it will be secure. However, it also means that if the user does pass that upload area UUID on to somebody else, that second user will also be able to upload/download/delete from that area as long as they also know the user access credentials.**

## List all upload areas
You may want to list all the covid upload areas. To do this you can use a switch on the list command, as below:

```
$ covid-util list -b
03b929c3-5e63-440d-9ab8-d48e160fd28c/ ux  muris-dataset-area 
3cb83d50-2be9-4aad-a58f-a44970606f2c/ ux  rocket-lab-area
c31944a3-483f-47e7-862d-20085a539f51/ ux  pi-micklem-area 
e91caaf0-9199-42c1-87cb-1ea5049309a7/ ux  UPLOAD_AREA_NAME 
4 items
```

As mentioned above ux refers to the permissions of the upload area for the user, which by default is upload (u) and delete (x).

_Note that within the system itself currently the only human-readable way to identify an area is through its name. As an administrator team, you may want to keep a spreadsheet of further details noting the purpose of different upload areas. A future iteration of `covid-util` may be able to keep additional details_

## Delete an upload area
Once you're sure that an upload area is no longer required you will want to delete it. For example, when all uploaded files have successfully entered archives.

**Please take great care when executing a delete command. No backups are being kept for upload areas so when it's gone, it's gone!**

To delete an area, select it and then run the delete command. For example,

```
$ covid-util select c31944a3-483f-47e7-862d-20085a539f51
Selected c31944a3-483f-47e7-862d-20085a539f51

$ covid-util delete -d
Confirm delete c31944a3-483f-47e7-862d-20085a539f51/? Y/y to proceed: Y
Deleting...
c31944a3-483f-47e7-862d-20085a539f51/
```

You may want to confirm the upload area has been deleted. To do this you can use the list command, as below:

```
$ covid-util list -b
03b929c3-5e63-440d-9ab8-d48e160fd28c/ ux  muris-dataset-area 
3cb83d50-2be9-4aad-a58f-a44970606f2c/ ux  rocket-lab-area
c31944a3-483f-47e7-862d-20085a539f51/ ux  pi-micklem-area 
3 items
```
For more information about the select command please read the [[covid-util user guide]].

**Please make every effort to delete upload areas that are no longer required. This is so that a) it's easier to see which areas are actually in use and b) to reduce storage costs. Hence, this is particularly important for upload areas that contain a large amount of data**