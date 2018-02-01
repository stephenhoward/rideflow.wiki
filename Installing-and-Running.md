This early in the project's lifecycle it runs inside a virtual environment, namely VirtualBox. It uses Vagrant and Ansible to set up the machine

    > cd vagrant/server
    > vagrant up

Once the machine is built and provisioned, there are a couple of steps to finish.

First, you will probably want to download the rideflow-manager project, so you can use a web interface with the server.  It has an ansible playbook that can be applied to the same VM.

Then, this handful of shell commands will get things off the ground:

    > vagrant ssh
    > sudo service nginx restart # nginx is not yet starting on boot (TODO)
    > sudo su - dev              # switch to the dev user
    > cd /rideflow
    > make configure
    > psql -U rideflow -f db/schema.sql rideflow  # install the database schema built in the last step
    > perl bin/add_user.pl                        # create a user so you can log in to the service
    > make manage                                 # start the service