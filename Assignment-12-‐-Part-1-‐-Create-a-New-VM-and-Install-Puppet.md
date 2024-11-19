# Directions

## Step 1:  Create a New Virtual Server (you MUST create a new one for this lab)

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

Before moving on to Part 2, let's do a quick test to make sure Puppet is working.

Make sure you are in your home directory:

```
cd ~
```
Then clone the start code in this repository:

[Starter Code](https://github.com/axbjos/inet4031-module12-puppet.git)

```
git clone https://github.com/axbjos/inet4031-module12-puppet.git
```

Change into the newly created local repository directory:

```
cd inet4031-module12-puppet
```

Look at the contents of the inet4031-manage-files.pp file.

For example:

```
cat inet4031-manage-files.pp
```

It should contain this:

```
file { '/tmp/hello.txt':
  ensure  => file,
  content => "hello, world\n",
}
```

A .pp file is a Puppet "Manifest" file. Read about [Puppet Manifest Files](https://www.puppet.com/docs/puppet/7/intro_puppet_language_and_code#lang_manifests)

The purpose of a Configuration Management System is to take over the configuration of a server and eliminate manual configuration.  The configuration that needs to be done on a server is defined as code that the Configuration Management System supports.

Puppet uses a Ruby style of programming language syntax. Configuration Management Systems such as Puppet define "resources" (configuration that needs to be done) using a **declarative** language. 

In the example manifest above, the resource to be managed by Puppet is to ensure that a file named "hello.txt" containing the content "hello, world" is always in the /tmp directory.

This is a non-sensical example.  All this code is doing to making sure a text file is in the temp directory. But is representative of how Puppet works at the basic level. We write code that defines **what** we want done, not **how we want done.**.  The code declares that a file, named hell.txt, must have the content "hello, world" and be located in the /tmp directory.

There is no code that pertains to **how** this gets done.  Puppet does it however Puppet does it.  The admin only need to define **what** needs to get done.

Now let's test that the Puppet Agent engine can process the manifest file and make changes to the server. 

Run the following:

```
sudo puppet apply inet4031-manage-files.pp
```

Verify that a new file named hello.txt was created in the /tmp directory and contains the text "hello world"

```
ls /tmp
```

You should see the hello.txt file

Now view the contents of the file:

```
cat /tmp/hello.txt
```

You should see "hello world"

**SUBMISSION 1**

Take a screen shot of you listing the /tmp directory with the hello.txt file there and the output of the cat /tmp/hello.txt command.

## Step 4: Clean Up

First, remove the file from /tmp. Need to use sudo since Puppet runs as the root user.

```
sudo rm /tmp/hello.txt
```

Then remove the Git Repository you cloned to test Puppet:

```
cd ..
rm -rf inet4031-module12-puppet
```

(The "rm -rf" command will delete the entire directory and everything in it. The -r means recursive, the -f means final - delete without asking if ok). 

**Shutdown the VM**  Don't "Save" it - shut it down (off).

From the command line you could do this:

```
sudo shutdown now
```

Or use the VirtualBox GUI to shutdown the VM.

**THIS IS YOUR TEMPLATE VM**

This Virtual Machine is now going to be used as a VM "Template."  It will be used to create a Clone that will be used for Parts 3 and 4.

End of Part 1.