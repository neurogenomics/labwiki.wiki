The following are ways to interact with and use Nathan Skene's Threadripper workstation (or really any computer) remotely.

# Remote ssh
Connect to the Threadripper via the command line (Mac Terminal) on your local machine. Ask Nathan Skene to create a username/password for you first.
ssh <username>@wmcr-nskene.med.ic.ac.uk

# Rstudio server
Connect to an Rstudio docker image that is running on the Threadripper.
Open the following in your web browser and login using your Threadripper username/password.
http://wmcr-nskene.med.ic.ac.uk:8787/

In order to set up a new image, or connect via a different port number.
Here is an example using scFlow (courtesy of Combiz Khozoie);

In the case of the scFlow docker image, it runs rstudio server and hosts it on port 8787 (inside the docker).  This is typical of most docker images running rstudio server.  So I run the docker image with this command:
docker run -d -v $HOME:/home/rstudio/home -e ROOT=true -p 8787:8787 combiz/scflow-docker

This -p 8787:8787bit forwards the port from inside of the docker image to the workstation, so it's -p <workstation_port>:<docker_port>.  If you wanted to run a new docker image then you could, for example, change this to : -p 8786:8787and then connect to http://wmcr-nskene.med.ic.ac.uk:8786/ etc. (may need to sudo ufw enable 8786  first).

# Jupyter notebook server

Connect to a remote Jupyter notebook on the Threadripper as if it were on your local computer.

For detailed instructions, follow this Tutorial. To summarise you:
If you haven't done so already, create a password for  Jupyter  on the Threadripper
jupyter notebook password
Start a Jupyter notebook instance on the Threadripper (via command line).
Access it using the following bash command on your local computer saved in your ~/.bashrc  or ~/.bash_profile
NOTE: make sure you change <username> to your actual Threadripper username first.
function tr_jupyter(){
    # Forwards port $1 into port $2 and listens to it
    ### Example of what the final command looks like ###
    ## ssh -N -f -L localhost:1080:localhost:1070 bschilder@wmcr-nskene.med.ic.ac.uk
    ### A more flexible function to use any port you want
    ssh -N -f -L localhost:$2:localhost:$1 <username>@wmcr-nskene.med.ic.ac.uk
    open http://localhost:$2/
}
Make sure the  function is loaded (e.g. source ~/.bashrc).
In command line, run: tr_jupyter 8888 8880, where 8888 is the port # that the Threadripper is running Jupyter on, and 8880 is the local port  that you want to forward Jupyter to.
This will open a Jupyter notebook folder in your web browser, which you can then use to open a Jupyter notebook. Importantly, this notebook has access to files on the Threadripper and runs commands using the Threadripper's computing resources.
If Jupyter doesn't automatically launch, you can also go to http://localhost:8880/ in your local web browser. There, you may need to enter to Threadripper account password.

# Remote Desktop
## Teamviewer
Download and install the Teamviewer app: https://www.teamviewer.com/en
Follow the instructions to create/login to a Teamviewer account.
Ask Nathan Skene for the Threadripper login credentials (Partner ID and password).


# Mount your remote computer to access files like they’re on your local machine.
## macFUSE mounting

Install macFUSE: https://osxfuse.github.io
Create the folder that will be used as an access point to your remote computer's folder system. Note; on newer versions of OSX (>=Catalina) you cannot create folders in your root directory. Instead you must create it in /Volumes:
sudo mkdir /Volumes/TR
sudo chown ${USER}:staff /Volumes/TR

Mount the remote computer:
sshfs <username>@wmcr-nskene.med.ic.ac.uk:/home/<username> /Volumes/TR -o allow_other -o noappledouble -o volname=TR -o follow_symlinks

[Optional] If you want to have these folders appear automatically on your Desktop, you can then create a symlink that will appear when you’ve mounted the volume. Note; this link will remain on your Desktop even when the remote computer is not mounted.
ln -s /Volumes/TR ~/Desktop

### Automated setup
The mounted subfolder will erase itself each time you umount it. To make this easier to remount each time, you can turn these commands into a function and add it to your  ~/.bash_profile  or ~/.bashrc .
nano ~/.bashrc

mountTR(){
        diskutil umount force /Volumes/TR
       
        sudo mkdir /Volumes/TR
        sudo chown ${USER}:staff /Volumes/TR
        sshfs <username>@wmcr-nskene.med.ic.ac.uk:/home/<username> /Volumes/TR -o allow_other -o noappledouble -o volname=TR -o follow_symlinks
}

The next step assumes your bash_profile/bashrc  have been sourced upon login.
If they haven't been, run source ~/.bash_profile  or source ~/.bashrc  first.
Then, simply run the function we created in command line.
mountTR()
The mounted folder should now appear, and be accessible via the link you created on your Desktop (if you did that step).

### Troubleshooting
When setting this up, you might run into this error:
mount_macfuse: mount point /Volumes/TR is itself on a macFUSE volume

This arises when you've previously (unsuccessfully) tried mounting the directory of the same name.
To overcome this, simply run the following (Note; make sure you type umount, not unmount)
umount /Volumes/TR

If the above approaches don't work for you, you can also try the suggestion here:
https://unix.stackexchange.com/questions/62677/best-way-to-mount-remote-folder

# Monitoring resource usage
Within a terminal session (either via ssh or local) type `htop` and you'll be able to monitor CPU & memory usage etc
