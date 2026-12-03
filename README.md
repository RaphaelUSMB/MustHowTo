# MustHowTo

This is a repository for getting started with deploying jobs to the Must data center.
My examples focus on my use case, AI training.
You can take a look at the `examples` folder for a quick start.

## Registration

To register to must, you should go [there](https://app.must-datacentre.fr/account/register/) and then fill the form.
You can then follow the instructions written at the bottom of the page.

## Getting to the server

Once you have registered, you should have a username, along with a password given to you by the support.

You can then connect to must simply by using `ssh <login>@<server>.in2p3.fr` and then input your password.

You can also create an ssh key using `ssh-keygen -t rsa  -b 4096 -C <my_mail>@<domain>.fr` and then check if the key exists at `~/.ssh/`.

If it does, you can do `ssh-add`.

Copy the key to the server: `ssh-copy-id -i ~/.ssh/id_rsa.pub <login>@<server>.in2p3.fr`.

Fill in the config at `~/.ssh/config` to register the connection like so.

```
Host must9
  HostName <server>.in2p3.fr
  User <login>
  IdentityFile ~/.ssh/id_rsa
```

You will then be able to connect directly using `ssh must9` (and the passphrase of your ssh key if you added one).

## The Tech Stack

### Apptainer

Apptainer needs to be installed, as you will need to build your image on your machine.
Documentation is available [here](https://apptainer.org/docs/user/main/build_a_container.html).

Apptainer is a container platform designed for HPC environments.
It can bootstrap from Docker images and uses a Linux distribution as a base, allowing you to use apt commands if needed.
You should always build your images on your machine (and test them), then transfer them to the remote server.
An example file looks like this:

```
Bootstrap: docker
From: <your_docker_image>

%post

# Commands to execute after the image was pulled. Usually pip commands for python images, but apt commands are also possible.

%environment

# Your environment variables
```

After defining your .def file, you can build your image using this command:<br>
`apptainer build <image_name>.sif <def_filename>.def`

After doing this, you can transfer your image by using scp like so:<br>
`scp <abs_path_of_file_to_transfer> <login>@<server>.in2p3.fr:/<path>/<filename>` 

### HTCondor
Must uses HTCondor, to generate jobs. It is already present on the remote server, but for testing purposes you can install it.
The most common commands you will need to use are the following:
- `condor_q`: This one lets you see the status of your jobs, and of the other jobs, as to know the workload on the server.
- `condor_submit <your_submit_file>`: This one lets you submit a job to the queue

A submit file is composed of different fields you can fill. The first is the executable you want to use. After, you can specify a universe, usually vanilla, then the output files, and finally request the resources you need before queuing.
Here is a minimal example submit_file :
```
executable=/usr/bin/apptainer
universe=vanilla

output=results.output.$(Process)
error=results.error.$(Process)
log=results.log

request_cpus = 1
request_memory = 1GB
request_disk = 1GB

queue
```

Some specifications are possible like `request_gpus` or `+wantGpuType` for launching with a gpu for example.
See [this](https://doc.must-datacentre.fr/batch/gpu/) for more details on more specifications.
