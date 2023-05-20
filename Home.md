# Image Collection and Training
This Wiki outlines the process of collecting and processing data for YOLO training. This can be done from any host machine, but the tutorial assumes MacOS. 

## Prerequisites
* Clone the [TAUV-Tools](https://github.com/Tartan-AUV/TAUV-Tools) GitHub repository. Run `$ git clone https://github.com/Tartan-AUV/TAUV-Tools.git` in terminal.
* Clone the [VideoLabeling](https://github.com/Tartan-AUV/VideoLabeling) GitHub repository. Run `https://github.com/Tartan-AUV/VideoLabeling.git` in terminal. 
* Make sure all necessary libraries and packages are installed on the host machine. Lists of these can be found in the Prerequisites section of the VideoLabeling repository [README.md](https://github.com/Tartan-AUV/VideoLabeling/blob/master/README.md#prerequisites) and the Prerequisites section of the video_extraction directory [README.md](https://github.com/Tartan-AUV/TAUV-Tools/tree/main/video_extraction#prerequisites) in TAUV-Tools.
* Download [VLC](https://www.videolan.org/vlc/) or some other .mp4 viewer.

## Retrieve rosbag data
This assumes that video data has been collected and saved to the Jetson as rosbag data. 
### Connecting to the Jetson 
1. Turn on the Jetson. Plug in the battery to the submarine powerboard, insert the key, and wait to see that the Jetson light turns on.
2. Turn on the router. Connect the power cable (plugs in to the left side of the box), switch on the router (switch on left side of the box next to the power plug), and see that the router lights turn on. 
3. Connect to the network. Connect the Jetson to the router via ethernet (pink cable directly from Jetson to router) and join the submariners-5g network from your host laptop (password is tartanauv). 
4. ssh to the Jetson. Use command `$ ssh tartanauv@tartanauv`. In the case that this raises the following error (or similar), use command `$ ssh tartanauv@10.0.0.10`. Password is tauv. 
> ssh: Could not resolve hostname tartanauv: nodename nor servname provided, or not known

### Transferring rosbag data to external drive
1. Plug SanDisk ssd into Jetson.
2. Mount the file system as follows:
    1. Run `lsblk` to list all connected drives, and find the one that follows `/dev/sdx1`.
        *  This will most likely be `/dev/sda1` but can be `/dev/sdb1`, `/dev/sdbc1`, or so on.
    2. Run `sudo mount -o rw,uid=1000,gid=1000,user,exec,umask=003 /dev/sda1 /home/tartanauv/data` to mount the ssd to the Jetson file system at location `/home/tartanauv/data`.
        * Replace `/dev/sda1` with whatever name you found on the first command.
3. Find the path to rosbag data. This is likely `/home/tartanauv/shared/bags/test` but may be different depending on the specified location at the time of rosbag collection. Ensure all bags are labeled with date of test as `YYYY-MM-DD-xx-xx-xx_xx.bag` by running `ls <path_to_bags>`. 
4. Run `sudo rsync -P -r <path_to_bags> /home/tartanauv/data`, replacing `<path_to_bags>` as found in step 3. This copies the folder containing rosbag data to the mounted ssd. There will be a progress bar for each individual bag. 

### Manage ssd on MacOS
1. Run `diskutil list` to list all partitions of the host disk. Find the `/dev/diskX` listed as (external, physical) that matches description of the ssd. An example using an ssd named "ExtremeSSD" with identifier `disk4s1` follows. 
> % diskutil list <br> dev/disk0 (internal): <br> ... <br> /dev/disk4 (external, physical): <br> #: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; TYPE &nbsp; NAME &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; SIZE &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; IDENTIFIER <br> 0: &nbsp; GUID_partition_scheme &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; *2.0 TB &nbsp;&nbsp;&nbsp;&nbsp; disk4 <br> 1: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Microsoft Basic Data &nbsp;&nbsp; ⁨ExtremeSSD &nbsp;&nbsp;&nbsp;&nbsp; 2.0 TB &nbsp;&nbsp;&nbsp;&nbsp; disk4s1

2. Run `diskutil mount /dev/diskXs1`. This will mount the ssd to the host MacBook file system, located at `/Volumes/<SSD_NAME>`. A confirmation like as follows will be printed.
> Volume ExtremeSSD on /dev/disk4s1 mounted 

`/Volumes/<SSD_NAME>/<bags_folder_name>` will be the input directory for video_extraction.

## Convert bags to mp4 videos
1. Navigate to `~/TAUV-Tools/video_extraction` in your host machine terminal. 
2. Run `python3 export_images.py <INPUT_DIR> --output_dir <OUTPUT_DIR>`. This command using the running example directory names is as follows, with an output folder named `proc` located on the ssd. 
> `python3 export_images.py /Volumes/ExtremeSSD/test --output_dir /Volumes/ExtremeSSD/proc`

Running this script creates a directory for each of the collected rosbags containing a subdirectory of .png images and an .mp4 video for each of the collected rostopics (usually darknet detections, depth, and color from front and bottom cameras).

## Make yaml files
1 Navigate to `~/VideoLabeling`
2 Ensure that the `default.yaml` is up to date with all necessary classes