### Prepare an AMI

1. Find a base Debian AMI

Here is the page of [Official Debian AMIs](https://wiki.debian.org/Cloud/AmazonEC2Image).  The one I chose was ami-116d857a (Debian 8.1, us-east-1, hvm x86_64 ebs).

2. Run the provision script

Once the EC2 instance is launched from the Debian AMI, connect to it as user `admin`.

Run the [provision script](https://raw.githubusercontent.com/eric-wu/redash/master/setup/bootstrap.sh) as root `sudo sh bootstrap.sh`.

Make sure no error is seen. Now verify all the components are installed and running.
