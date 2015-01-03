Welcome to the docker wiki!
# Easy Install

The easiest way to get going is by using the docker file:
https://github.com/dndtools/docker
in a
http://boot2docker.io/

The main philosophy of docker is creating images that fullfill a specific task, these are then run and stored in containers. A container is a way of storing data and running the actual OS inside to provide the desired services.
Doing this correctly makes it a lot easier, but there are a few additional steps:

1. Get a docker capable system up and running
2. Create a storage access container, so that you can easily SFTP for backups / maintenance
3. Create the webserver, which only handles the DNDtools this and nothing else


boot2docker is non-persistent (any changes are lost on reboot), but you can mount external shared disks to serve as storage. Amongst your own data this is where the containers (or 'instances' of the docker image will store it's data).

by default in virtualbox you can access the shared storage via:

`/mnt/sda1/var/`

depending on the host virtual machine, you could also get another path like:

`/mnt/sda/var/`

The actual data of containers is root access only, to get easier access through a more controlled means, you should create a storage volume access container.

We will need to create and setup some folders in the boot2docker shell on the persistant storage partition:
    sudo su
    mkdir /mnt/sda1/data/
    chmod 777 /mnt/sda1/data/
    mkdir /mnt/sda1/data/dndtools
    mkdir /mnt/sda1/data/dndtools/sqlite
    mkdir /mnt/sda1/data/dndtools/www

Note that you can already sftp into the boot2docker file system and find your files in `/mnt/sda1/data/dndtools`. Tightening security can be done when you are more familiar with docker, for now we can just focus on getting it to run dndtools first. The username and password are the same as for ssh: `username: docker    password: tcuser`

upload your sqlite to the sqlite dir now
unpack the dndtools repo to the www dir now

The next step is to create the storage volumes into a container that will only run while you want it to. The volumes are always available to other containers, even if a certain container is not running. This allows containers to easily share access to files and folders.

    docker run -d \
        -v /mnt/sda/var/dndtools/sqlite/dndtools.sqlite:/data/dndtools.sqlite \
        -v /mnt/sda/var/dndtools/website/:/dndtoolsrepo \
        --name dnddata debian:stable \        

You can ssh into boot2docker from your host system, by using 
`ssh docker@<ip of boot2docker>`
`password: tcuser`

Then run:

`docker ps -a` to show all known dockers, and if they are running or not.

`docker start dnddata` in case dnddata is not running

`docker exec -it dnddata bash` to open up a shell inside the dnddata docker

You can then set up sftp access by using apt-get commands for adding the packages and such.
Now you have a docker container that can access the files, without needing the actual webserver to be running.

Next up lets get dndtools webserver to start each time you start the boot2docker virtual machine. You can change the command anyway you like, but I found this to be the easiest path to get it to work.

    docker run --restart=always -p 8000:8000 -d\
      --name="dndtools" \
      --volumes-from dnddata \
      dndtools/dndtools:master

You can also ssh into this docker using:
`docker exec -it dndtools bash`

Change admin password (since all pwds are blanked)

    python manage.py shell
    >>> from django.contrib.auth.models import User
    >>> users = User.objects.all()
    >>> user = users[0]
    >>> user.username
    >>> user.set_password('dndtools')
    >>> user.save()
    >>> ^Z

Now you can log in into http://<IP of boot2docker>:8000/admin with username dndtools, password dndtools.
If you have trouble logging in and need to do some queries on the user data, python shell can make this possible.

    >>> from django.contrib.auth.models import User
    >>> users = User.objects.all()
    >>> user = users[0]
    >>> user.username

prints the username of the selected user

More examples: https://docs.djangoproject.com/en/1.7/topics/auth/default/

