# Directions

##Step 1:  Create a New Virtual Server (you MUST create a new one for this lab)

Create a new Virtual Machine similar to prior assignments:

- Ubuntu 24.04
- NAT and Host Only Adapters.
- 2GB RAM, 1 or 2 CPU's.
- Name the Virtual Machine:  ub24template1

- When the OS installation is complete, reboot the machine, and log into it.

- Update the package repos on the server and upgrade it.

```
sudo apt update && apt upgrade
```

## Step 2: Install Puppet Agent

Use apt (aptitude package manager) to install the puppet agent.

```
sudo apt install puppet
```

Verify Puppet is working (it should return a version number - if you get "command not found" something is wrong:

```
puppet --version
```
The version of Puppet available on Ubuntu package repo's should be 8.4.0 ( or thereabouts )

When using the "apt" package manager to install software on an Ubuntu server, unless other modifications are made, Ubuntu will install the latest version of the software its on its own repositories.  In this case, the software is not coming from Puppet. 

Ubuntu has package maintainers (actual people) whose job is to compile, configure, and package up various open source software and make it conveniently installable via apt.

However Ubuntu's versions of open source software (like Apache, MySQL, Puppet, etc) will usually be a couple of releases old.

If we wanted a specific version of Puppet or any piece of software - and in the real world you usually DO need a specific version - more configuration is needed.

## Step 3: Test Puppet

Make sure you are in your home directory:

```
cd ~
```
Then create a new directory:

$ mkdir <userinitials>_inet4031_puppet_assignment11

For example:

$ mkdir jea_inet4031_puppet_assignment11

Change into that directory

$ cd <the directory name you created above>

Now create a simple manifest file that adds a file to the /tmp directory.

Create the file and name it testing_puppet.pp

Use your editor of choice: nano or vi.  At this point doesn't matter which editor.  Just create the file.

Inside the testing_puppet.pp file put this:

file { '/tmp/hello.txt':
  ensure  => file,
  content => "hello, world\n",
}

Save the file and exit.

Now lets test that the Puppet Agent engine can process the manifest file and make changes to the server.  In this case, the manifest simply defines that a file should exist in /tmp.

Run the following:

$ sudo puppet apply testing_puppet.pp

A new file hello.txt should be created in the /tmp directory and should contain the text "hello world"

List the /tmp directory to see if the hello.txt file was created:

$ ls /tmp

You should see the hello.txt file

Now view the contents of the file:

$ cat /tmp/hello.txt

You should see "hello world"

**SUBMISSION 1**

Take a screen shot of you listing the /tmp directory with the hello.txt file there and the output of the cat /tmp/hello.txt command.

## Step 4: Clean Up

Remove the artifacts created in Steps 3.

Remove the file from /tmp.  For example:

rm /tmp/hello.txt

Remove the .pp file your created  and the directory you created. Delete it all with one command like this.  This will remove the directory and everything in it (the -r means recursive, the -f means final - delete without asking if ok).  For example:

rm -rf jea_inet4031_puppet_assignment11

Shutdown the VM.  Don't "Save" it - shut it down (off).

From the command line you could do this:

sudo shutdown now

Or use the VirtualBox GUI to shutdown the VM.

**THIS IS YOUR TEMPLATE VM**

This Virtual Machine is now going to be used as a VM "Template."  It will be used to create a Clone that will be used for Parts 3 and 4.

End of Part 1.