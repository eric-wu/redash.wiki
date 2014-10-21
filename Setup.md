There is a provisioning script available that works on Ubuntu 12.04, Ubuntu 14.04 and Debian Wheezy. This script installs all needed dependencies and creates basic setup.

To ease the process, there are also images for AWS and Google Compute Cloud. These images created with the same provision script using Packer.

## Create an instance

### Google Compute Engine

First, you need to add the images to your account:

```bash
$ gcutil addimage redash-040b563 gs://redash-images/redash-040b563.tar.gz
```

Then you need to launch an instance with this image. We use n1-standard-1 instance type with SSD based boot disk.

Now proceed to "Setup".

### AWS

Launch the instance with from the pre-baked AMI:

eu-west-1: https://console.aws.amazon.com/ec2/home?region=eu-west-1#LaunchInstanceWizard:ami=ami-f49f3183  
us-east-1: https://console.aws.amazon.com/ec2/home?region=us-east-1#LaunchInstanceWizard:ami=ami-f0b63298   

If you want to launch it in a different region, please let us know and we will generate a new image.

Now proceed to ["Setup"](#Setup).

### Other

Download the provision script and run it on your machine. Note that:

1. You need to run the script as root.
2. It was tested only on Ubuntu 12.04, Ubuntu 14.04 and Debian Wheezy.

## Setup

Once you created the instance with either the image or the script, you should have a running
re:dash instance with everything you need to get started. Still there are a few steps that you
need to manually do to complete the setup:

### Users & Google Authentication setup

1. Change password for the admin user.
2. Setup Google OAuth, if needed.
3. Create new users, if needed.

### Datasources

3. Edit the `.env` (`/opt/redash/.env`) file with your favorite editor:
   * `REDASH_GOOGLE_APPS_DOMAIN`: Google Apps domain you want to authenticate with. _**If you leave this empty, anyone will be able to access your re:dash instance**_.
   * `REDASH_COOKIE_SECRET`: some random secret string to sign your cookies with.

4. Create new data source (see [this wiki page](https://github.com/EverythingMe/redash/wiki/Managing-data-sources) for options):

  ```bash
  $ cd /opt/redash/current
  $ bin/run ./manage.py ds new "name" "type" "options"
  ```

  (of course replace `name`, `type` and `options` with relevant values)

5. As long as you use Google Auth login, users will be created automatically, but for your user to be an admin it needs to be created before your first login:

  ```bash
  $ cd /opt/redash/current
  $ bin/run ./manage.py users create "name" "email" --google --admin
  ```
  
  Again, replace `name` and `email` with relevant values. (read [this wiki page](https://github.com/EverythingMe/redash/wiki/Users-management) for more user management options)
6. Open re:dash in your browser, login and enjoy.

If this is a production setup, you should enforce HTTPS and make sure you set the cookie secret.