The following are ways to interact with and use Nathan Skene's [Threadripper workstation](https://www.lenovo.com/us/en/think-workstations/thinkstation-p-series-towers/ThinkStation-P620/p/33TS3TPP620) \(or really any computer\) remotely.


# Preventing crashes

Certain programs within applications \(e.g. Rstudio/R/Python\) will try to parallelise many processes. But an ongoing issue seems to be that the Threadripper doesn't always close these processes \(e.g. when you force  an R command to stop early\). This means that processes can accumulate, causing applications like Rstudio to crash, even or cause the whole machine to crash/restart\! 

To avoid this, you have to pay close attention to how many resources you're using with a manager software like htop. Simply open a command line window on the Threadripper \(via Teamviewer or via a remote ssh session\) and enter:

`htop`

This will show all of the processes currently running on the Threadripper. 

You can then `kill` the ones that are no longer needed.

---

# Remote ssh

Connect to the Threadripper via the command line \(Mac Terminal\) on your local machine. Ask Nathan Skene to create a username/password for you first.

`ssh <username>@wmcr-nskene.med.ic.ac.uk`

---

# Rstudio server

Connect to an Rstudio docker image that is running on the Threadripper.

Open the following in your web browser and login using your Threadripper username/password.

[http://wmcr\-nskene.med.ic.ac.uk:8787/](http://wmcr-nskene.med.ic.ac.uk:8787/)

In order to set up a new image, or connect via a different port number. 

Here is an example using scFlow \(courtesy of Combiz Khozoie\);

In the case of the scFlow docker image, it runs rstudio server and hosts it on port 8787 \(inside the docker\).  This is typical of most docker images running rstudio server.  So I run the docker image with this command:

`docker run -d -v $HOME:/home/rstudio/home -e ROOT=true -p 8787:8787 combiz/scflow-docker`

This `-p 8787:8787`bit forwards the port from inside of the docker image to the workstation, so it's `-p <workstation_port>:<docker_port>`.  If you wanted to run a new docker image then you could, for example, change this to : `-p 8786:8787`and then connect to [http://wmcr\-nskene.med.ic.ac.uk:8786/](http://wmcr-nskene.med.ic.ac.uk:8786/) etc. \(may need to `sudo ufw enable 8786`  first\).

---

# Jupyter notebook server

Connect to a remote Jupyter notebook on the Threadripper as if it were on your local computer.

For detailed instructions, follow this [Tutorial](https://ljvmiranda921.github.io/notebook/2018/01/31/running-a-jupyter-notebook/). To summarise you:

1. If you haven't done so already, create a password for  Jupyter  on the Threadripper

```
jupyter notebook password
```

1. Start a Jupyter notebook instance on the Threadripper \(via command line\).
2. NOTE: make sure you change `<username>` to your actual Threadripper username first.
    Access it using the following bash command on your local computer saved in your 

```
function tr_jupyter(){
    # Forwards port $1 into port $2 and listens to it
    ### Example of what the final command looks like ###
    ## ssh -N -f -L localhost:1080:localhost:1070 bschilder@wmcr-nskene.med.ic.ac.uk 
    ### A more flexible function to use any port you want
    ssh -N -f -L localhost:$2:localhost:$1 <username>@wmcr-nskene.med.ic.ac.uk 
    open http://localhost:$2/
}
```

1. Make sure the  function is loaded \(e.g. 
2. In command line, run: 
3. This will open a Jupyter notebook folder in your web browser, which you can then use to open a Jupyter notebook. Importantly, this notebook has access to files on the Threadripper and runs commands using the Threadripper's computing resources. 
    1. If Jupyter doesn't automatically launch, you can also go to 

---

# macFUSE mounting

## Mount your remote computer to access files like they’re on your local machine.

1. Install [macFUSE](https://osxfuse.github.io/). 
2. Create the folder that will be used as an access point to your remote computer's folder system. 

```
sudo mkdir /Volumes/TR
sudo chown ${USER}:staff /Volumes/TR
```

1. Mount the remote computer:

```
sshfs <username>@wmcr-nskene.med.ic.ac.uk:/home/<username> /Volumes/TR -o allow_other -o noappledouble -o volname=TR -o follow_symlinks
```

1. \[

```
ln -s /Volumes/TR ~/Desktop
```

## Automated setup

The mounted subfolder will erase itself each time you umount it. To make this easier to remount each time, you can turn these commands into a function and add it to your  `~/.bash_profile`  or `~/.bashrc` .

```
nano ~/.bashrc
```

```
mountTR(){
        diskutil umount force /Volumes/TR 
        
        sudo mkdir /Volumes/TR
        sudo chown ${USER}:staff /Volumes/TR
        sshfs <username>@wmcr-nskene.med.ic.ac.uk:/home/<username> /Volumes/TR -o allow_other -o noappledouble -o volname=TR -o follow_symlinks
}
```

The next step assumes your `bash_profile/bashrc`  have been sourced upon login. 

If they haven't been, run `source ~/.bash_profile`  or `source ~/.bashrc`  first. 

Then, simply run the function we created in command line.

```
mountTR()
```

The mounted folder should now appear, and be accessible via the link you created on your Desktop \(if you did that step\).

## Troubleshooting

When setting this up, you might run into this error:

```
mount_macfuse: mount point /Volumes/TR is itself on a macFUSE volume
```

This arises when you've previously \(unsuccessfully\) tried mounting the directory of the same name. 

To overcome this, simply run the following \(Note; make sure you type **umount**, not **unmount**\)

```
umount /Volumes/TR
```

If the above approaches don't work for you, you can also try the suggestion here:

[https://unix.stackexchange.com/questions/62677/best\-way\-to\-mount\-remote\-folder](https://unix.stackexchange.com/questions/62677/best-way-to-mount-remote-folder)

---

# Teamviewer

1. Download and install the Teamviewer app: 
2. Follow the instructions to create/login to a Teamviewer account.
3. Ask Nathan Skene for the Threadripper login credentials \(Partner ID and password\).

---

# Core / memory management

Managing core and memory usage is important when using the Threadripper. 

Programs like Rstudio are not very good at cancelling processes on the machine that you ended with Rstudio \(e.g. via `CTRL+C` or `ESC`\). This means that you can easily clog up the Threadripper with jobs you thought you cancelled already, but are actually still running indefinitely in the background.

## htop

The easiest way to kill processes on the TR is to use [htop](https://htop.dev/). 

In command line:

1. `htop`
2. Hit spacebar to select the processes you want to affect \(use the up/down keys or click to move around\). Hit spacebar again on the same item to deselect. Use `SHIFT+U` to deselect all items.
    1. `/usr/lib/rstudio/libexec/QtWebEngineProcess`...
        When trying to kill Rstudio processes, look for rows with something similar to the following in the 
3. You can sort the processes according to different columns \(including 
    1. **%MEM** 
4. Hit `k` and then `9` on your keyboard. Then hit `Enter`. This will kill the selected processes.
    1. Note, unless you have root privileges, you can only kill processes that you started \(i.e. 

htop is also quite handy for Macs, and can be easily installed via _[brew](https://formulae.brew.sh/formula/htop)_ [here](https://formulae.brew.sh/formula/htop).
