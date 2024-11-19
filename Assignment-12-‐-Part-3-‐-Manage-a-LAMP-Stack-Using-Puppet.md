# Directions

## Step 1:  Review the inet4031-manage-lamp.pp a Manifest File

Puppet can manage packages on a system by using the "package" resource.  inet4031-manage-lamp.pp is a sample Puppet Manifest that installs Apache2 and PHP.  

View it (make sure you are in the repo directory you cloned in Part 3):

```
cat inet4031-manage-lamp.pp
```

The following Puppet Ruby should be seen:

```
package { 'apache2':
  ensure => installed,
}

package { 'php':
  ensure => installed,
  notify  => Service['apache2'],
  require => [Package['apache2']],
}

service { 'apache2':
  ensure => running,
  enable => true,
  require => [Package['apache2'], Package['php']]
}
```

Notice again the "declarative" nature of Puppet's syntax.  Nowhere above does it indicate "how" Apache will be installed.  Will it be installed via "apt", via manual install of packages (dpkg), snap, some other means.  As the admins we don't know.  And we don't care.  We just want to make sure that Apache is installed.  Let Puppet take care of the rest.

Also notice that this file defines a couple of things:

- Define the package we want to be installed. 
- Define what we want the state of the service to be once it is installed.

First we define that the Apache2 package is installed.  Then "require" that Apache2's service state be running and enabled (so it starts up after a reboot).  

Since this will be a LAMP stack, we are also installing the PHP programming language.  Look at the keywords used in the code.  Indeed we want the Apache2 server running, but it should only be running if we also have the php package installed, which should also only be installed if the apache2 package is already installed.

This code essentially defines...as code...what you did manually in Module 7.

***Declarative vs. Imperative Languages***

Rather than defining that process as a "list of steps" like a programming language, Puppet defines the process "declaratively."  The manifest declares what the end state should be.  In the manifest we only need to declare what we want to be installed and running.  How that gets done is up to Puppet.

***QUESTION 2***

In a short paragraph explain the difference between a declarative and imperative language.  Please don't search the web.  Use the Lecture Presentation for this module.

## Step 3: Test that Apache is Working

Apply the manifest and then verify that Apache and PHP are working:

```
sudo puppet apply inet4031-manage-lamp.pp
```

Use your browser to navigate to your VM's IP address.  Make sure you see the Apache2 default webpage.

 
***SUBMISSION ITEM 5*** 

A terminal screen shot of Puppet successfully applying the manifest and the result and a screenshot of the default Apache page in a browser.  Take screenshot of the browser that include the whole window.

## Step 4: Add a the PHP MySQL Connector

Add the following package to your manifest.  Put the section for php-mysql right after the section for PHP.

php-mysql

Save the role manifest file and apply the changes to the server:

```
sudo puppet apply inet4031-manage-lamp.pp
```

## Step 5: Test that PHP is Working

Now let's test that the PHP programming language is working.

Let's have Puppet manage a "phpinfo.php" page.

Locate the sample "phpinfo.php" page in the repository.

Verify that you see this code in the file:

```
<?php
phpinfo()
?>
```

Similar to managing the file from Part 1, put this code directly above the "service" definition at the end of the manifest.  This code will ensure that the phpinfo.php file is always in /var/www/html.

```
file { '/var/www/html/phpinfo.php':
  source => '/home/jaxberg/puppet_dev/phpinfo.php',
  notify  => Service['apache2'],
  require => [Package['apache2']]

}
```

Apply the manifest again:

```
sudo puppet apply lamp_stack_server.pp
```

Navigate to the IP address of the server and add /phpinfo.php to the end of the URL like this:

[http://<ipaddressofyourvm>/phpinfo.phpLinks to an external site.](http://%3Cipaddressofyourvm%3E/phpinfo.php)

 

***SUBMISSION ITEM 6***

Screen shot the test php page and add it to your document.


## Step 6: (OPTIONAL) Add MariaDB to the LAMP Stack Role Manifest (+10 points extra credit if you do)

Edit the manifest again and at the bottom of the file, AFTER the services entry for Apache, add code to also install the Mariadb MySQL database.

Alternatively create a separate manifest file for MariaDB.  Name it something like mariadb_server.pp

Simply have Puppet add the mariadb-server package.Nothing else is required. 

MariaDB will both need a "package" definition and a "service" definition.  Just like in Assignment 7, use "mariadb-server" for the package that needs to be installed.  The "service" name will be different.  What service name did we check the status of for the MariaDB server?  Go back and review how you did this in Assignment 7.

Take a screen shot of you logged into MySQL using:

```
sudo mysql
```

**SUBMISSION ITEM 6**

Create a GitHub repository of your Puppet code. 

- Create a new repository on GitHub with a name that makes sense for you. 
- What would you name it if you were going to show it to somebody?
- When creating the new repository on GitHub, put in a description, have it add a default README.
- Once created, clone your new repo to your HOME directory on the VM you have been working on for this Assignment.
- Copy only the .pp files from the Sample Code repository to your repository. Don't overwrite the README you created in your repo.
- Push the local repo up to GitHub

REMEMBER: Name your Repository something not dorky. Make it look professional.

These files are Puppet Manifest Code.  This code defines our infrastructure, so lets treat it like code.

Make sure you have a descriptive README file!!!!  Think about what people need to know about these files.

Add the link to the remote online repository and add it to your Document.
 
## Step 7: IT Automation

Now that we have:

- Ability to create new VM's via clones
- Provision and configured infrastructure using Puppet Automation
- It would be pretty easy to create ANOTHER LAMP stack server environment.

We are always creating new environments in the on our laptops and in the datacenter:

- for developing code
- for testing code
- for staging code
- for production code

Every time we create a new VM in any one of those environments we need it to be created:

- consistently
- quickly 
- using a highly repeatable process
 

FOR this last Step:

- Make sure your Puppet Manifest files (.pp) are in your GitHub repo.
- Shutdown the clone you used to develop your manifests.
- Create another Linked Clone using the same process as before and start it up.
- Login to the new clone.
- Use Git to clone your Puppet GitHub repository.
- Use Puppet to apply your LAMP stack Manifest.
- Submit screenshots of some sort that showed you did the above.

 

**FINAL QUESTION**


In the preceding steps we automated IT Infrastructure by implementing a process to quickly create new VM's and then installing the software we need using a Config Management System (Puppet).  We clone the VM and then have Puppet run the Manifest we need.  We might have a LAMP manifest, Flask manifest, an Oracle Database manifest, an MQTT server manifest, etc.  All sort of things we might turn a server into.

Another way to consistently and in a repeatable way would be to create a VM template with the components ALREADY INSTALLED:


If we want a plain Ubuntu  - we clone that template.
If we want an Ubuntu system with LAMP - we clone that template.
If we want Ubuntu with the Flask framework installed - we clone that template.
If we want Ubuntu with MQTT installed - we clone that template.
So if doing the above - we would need to manage multiple templates.

What would be the advantages of automating by using pre-configured templates versus using Puppet?

In other words having pre-configured stack VM's vs. a more plain-vanilla VM that we use Puppet automation to install the stuff we need?

What would be the disadvantages?

Submit your ponderings to the document you created for this assignment.