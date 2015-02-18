It's recommended to upgrade your re:dash instance once there are new releases, to benefit from new features and bug fixes. The upgrade process is relatively simple, and assuming you used one of the base images we provide, you can just use the [Fabric](http://www.fabfile.org/) script provided here: https://gist.github.com/arikfr/440d1403b4aeb76ebaf8

Even if you didn't use the image, it's very likely you can reuse most of this script with small modifications. What this script does is:

1. Find the URL of the latest release tarball (from [GitHub releases page](github.com/everythingme/redash/releases)).
2. Download it.
3. Create new directory for this version (for example: `/opt/redash/redash.0.5.0.b685`).
4. Unpack that (`tar -C {dir} -xvf {tarball path}`).
5. Link `/opt/redash/.env` file into this directory.
6. Apply any new migrations.
7. Link `/opt/redash/current` to new version.
8. Restart web server and celery workers.