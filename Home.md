# Image Collection and Training
This Wiki outlines the process of collecting and processing data for YOLO training. This can be done from any host machine, but the tutorial assumes MacOS. 

## Prerequisites
* Clone the [TAUV-Tools](https://github.com/Tartan-AUV/TAUV-Tools) GitHub repository. Run `$ git clone https://github.com/Tartan-AUV/TAUV-Tools.git` in terminal.
* Clone the [VideoLabeling](https://github.com/Tartan-AUV/VideoLabeling) GitHub repository. Run `https://github.com/Tartan-AUV/VideoLabeling.git` in terminal. 
* Make sure all necessary packages are imported. This includes opencv-python, opencv-contrib-python, ffmpeg, 
* Download [VLC](https://www.videolan.org/vlc/) or some other .mp4 viewer.

## Retrieve rosbag data
This assumes that data has been collected and saved to the Jetson as rosbag data. 
### Connecting to the Jetson 
1. Turn on the Jetson. Plug in the battery to the submarine powerboard, insert the key, and wait to see that the Jetson light turns on.
2. Turn on the router. Connect the power cable (plugs in to the left side of the box), switch on the router (switch on left side of the box next to the power plug), and see that the router lights turn on. 
3. Connect to the network. Connect the Jetson to the router via ethernet (pink cable directly from Jetson to router) and join the submariners-5g network from your host laptop (password is tartanauv). 
4. ssh to the Jetson. Use command `$ ssh tartanauv@tartanauv`. In the case that this raises the error 
> ssh: Could not resolve hostname tartanauv: nodename nor servname provided, or not known
or similar, use command `$ ssh [tartanauv@10.0.0.10](mailto:tartanauv@10.0.0.10)`. Password is tauv. 
At this point, yo

`df -h` to list all drives
sudo unmount path
otherwise just remove

### Transferring rosbag data to external drive


1. Plug SanDisk ssd into Jetson.
2. Mount the file system as follows:
    1. `lsblk` to list all connected drives, find the one that follows `/dev/sdx1`
        *  will most likely be `/dev/sda1` but can be `/dev/sdb1` or so on
    2. `sudo mount -o rw,uid=1000,gid=1000,user,exec,umask=003 /dev/sda1 /home/tartanauv/data`
        * replace `/dev/sda1` with what you found on the first command
3. Find the path to rosbag data. This is likely `/home/tartanauv/shared/bags/test` but may be different. Ensure all bags are labeled with date of test with YYYY-MM-DD-xx-xx-xx_xx.bag by running ls
4 `sudo rsync -P -r /home/tartanauv/shared/bags/test /home/tartanauv/data`. There will be a progress bar for each individual bag

### Manage ssd on MacOS
1 `diskutil list` Find the /dev/diskX listed as (external, physical) that matches description of the ssd. Note identifier ex: disk4s1
2 Mount ssd to MacBook. `diskutil mount /dev/diskXs1` 
Volume ExtremeSSD on /dev/disk4s1 mounted
Located at /Volumes/<SSD_NAME> This will be the input directory for video_extraction

## Convert bags to mp4 videos
1 Navigate to `~/TAUV-Tools/video_extraction`.
2 Run `python3 export_images.py <INPUT_DIR> --output_dir <OUTPUT_DIR>
ex: python3 export_images_multiprocessing.py /Volumes/ExtremeSSD/test --output_dir /Volumes/ExtremeSSD/proc
This makes a folder for each of the collected rosbags containing .png images and .mp4 videos for each of the collected topics (usually darknet detections, depth, and color from front and bottom cameras).

## Make .yaml files
1 Navigate to `~/VideoLabeling`
2 Ensure that the `default.yaml` is up to date with all necessary classes