Create AWS Linux instance
Create three extra volumes
Attach them to the AWS linux instance for MongoDB, note the instance-ID as this will be used during the attachment. Before you confirm the attachment you are given this prompt
> Note: Newer Linux kernels may rename your devices to /dev/xvdf through /dev/xvdp internally, even when the device name entered here (and shown in the details) is /dev/sdf through /dev/sdp.

Putty or SSH into the AWS Linux instance
run
`ls /dev`

note the volume names for the mount points in mongo

Follow these instructions to install MongoDB on AWS Linux
[Install Mongo DB](http://docs.mongodb.org/ecosystem/platforms/amazon-ec2/#deploy-mongodb-ec2)

Once you've completed the install make sure you edit the security group in AWS to allow the correct access to the MongoDB ports.
