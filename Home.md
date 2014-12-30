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

by default you can access the shared storage via:
- /mnt/sda/var/

The actual data of containers is root access only, to get easier access through a more controlled means, you should create a storage volume access container.

    docker run -d \
        -v /mnt/sda/var/dndtools/sqlite/dndtools.sqlite:/data/dndtools.sqlite \
        -v /mnt/sda/var/dndtools/website/:/dndtoolsrepo \
        --name dnddata debian:stable \        

You can ssh into this docker, by using 
`ssh docker@<ip of boot2docker>`
`password: tcuser`

Then run:
`docker start dnddata`
`docker exec -it dnddata bash`
You can then set up sftp access by using apt-get commands for adding the packages and such.
Now you have a docker container that can access the files, without needing the actual webserver to be running.

Next up lets get dndtools webserver to start each time you start the boot2docker virtual machine. You can change the command anyway you like, but I found this to be the easiest path to get it to work.

    docker run --restart=always -p 8000:8000 -it \
      --name="dnddata" \
      --volumes-from dndsftp \
      --Name="dndtools"
      dndtools/dndtools:1.0.0

You can also ssh into this docker using:
`docker exec -it dndtools bash`

Change admin password (since all pwds are blanked)

    python manage.py shell
    >>> from django.contrib.auth.models import User
    >>> users = User.objects.all()
    >>> user = users[0]
    >>> user.set_password('dndtools')
    >>> user.save()
    >>> ^Z

Now you can log in into http://<IP of boot2docker>:8000/admin with username dndtools, password dndtools.
If you have trouble logging in and need to do some queries on the user data, python shell can make this possible.

    from django.contrib.auth.models import User
    >>> users = User.objects.all()
    >>> user = users[0]
    >>> user.username

prints the username of the selected user

More examples: https://docs.djangoproject.com/en/1.7/topics/auth/default/


