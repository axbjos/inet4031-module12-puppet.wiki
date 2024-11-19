# Directions

In this part we will use Puppet to manage users on a server. 

Instead of adding users manually or automating it with a script like we did in Assignment 9, here we are going to define the users we need added to the system in a Puppet Manifest and let Puppet do the work for us.  No need to do the manual adding of users nor developing Python code that automates command line commands.  Instead we use a Puppet manifest to declare which users we want on the system.

**Do this work on the VM you cloned in Part 2.**

## Step 1: Manage the Users/Groups Manifest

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

Look at the contents of the inet4031-manage-users.pp file.

For example:

```
cat inet4031-manage-users.pp
```

It should contain the following:

```
group { 'group01':
  ensure => present,
}

group { 'group02':
  ensure => present,
}

user { 'user04':
  ensure => present,
  shell => '/bin/bash',
  password => '$6$xyz$RS.wHeM.mhNC0lxrp5Zds0ubSAKobEjpYvIWroBijzmu0tuqfQ1C6iBejYnxrEonuCOM0jgFUF3Dc038gW2.D.',
  groups => 'group01', 
  managehome => true,
}

user { 'user06':
  ensure => present,
  password => 'user06',
  groups => ['group01','group02'],
}
```


Step 2: Apple the Users/Groups Manifest

Now have Puppet "apply" the manifest to the system:

$ sudo puppet apply inet4031-manage-users.pp
 
Now let's test that the users and groups were created successfully.

**SUBMISSION ITEM 3:**

Run the following commands:

```
cat /etc/passwd
cat /etc/group
```

Copy paste the output of the above commands into your document ONLY IF you see user04 and user06 in the passwd file and you see the group01 and group02 groups in the group file. 

If you don't see these users/groups - something didn't work.

If you see user04 and user06 in the passwd file and the groups in the group file, the test those users.

Try to log in as user04 and user06.

Log out of the server and log back in using "user04" as the user. 

Use "user04" as the password (like it was in Lab 9).  Notice that the .pp file says something completely different.  It doesn't say "user04" but instead has $6$xyz$RS.wHeM.mhNC0lxrp5Zds0ubSAKobEjpYvIWroBijzmu0tuqfQ1C6iBejYnxrEonuCOM0jgFUF3Dc038gW2.D. as the password.  This will be explained in a moment.

For now (remember use user04 as the password:

```
ssh user04@<ipaddressofyourvm>
```

Were you able to login?  It should have worked.  If not something went wrong and you'll need to troubleshoot.

Now log out of the server again.

Attempt to log in as "user06" using the "user06" password.   **You should not be able to log in as user06.**  


**QUESTION 1*

Why do you think you were not able to log in as user06?  (just write down what you think at this point) Don't read ahead and come back and "fix" this question. What are you thinking right now?

## Step 3: Fix user06

In this step we are going to fix user06 since that user cannot log into the system.

First let's fix user06's password.

**Hints for this Step:**

Use the Puppet documentation link here: [https://www.puppet.com/docs/puppet/8/types/userLinks to an external site.](https://www.puppet.com/docs/puppet/8/types/user) to view the available attributes for having Puppet manage users on a system.

Let's look at user04 as a example since it has "more stuff" than user06 does.

Let's breakdown the entry for user04 in the sample code:

```
user { 'user04':
  ensure => present,
  shell => '/bin/bash',
  password => '$6$xyz$RS.wHeM.mhNC0lxrp5Zds0ubSAKobEjpYvIWroBijzmu0tuqfQ1C6iBejYnxrEonuCOM0jgFUF3Dc038gW2.D.',
  groups => 'group01', 
  managehome => true,
}
```

Here is what each option does:

ensure =>    This option declares the state we want for the user.  Options are "present" or "absent" (more on that in a bit)

shell =>   Specifies the default shell the user will use when they log in. 

password =>  The initial password for the user. 

groups => The group or groups the user belongs to.  Notice that user06 belongs to two group, so we used an Puppet array.

managehome => Using the Puppet documentation link here: [https://www.puppet.com/docs/puppet/8/types/userLinks to an external site.](https://www.puppet.com/docs/puppet/8/types/user) to look up what this option is doing.

First Let's Fix user06's Password:

user06's entry in the manifest file is missing some stuff.

Let's focus on the password option, since that is what we need to fix first. Don't modify any of user06's other options at this time.

Look at the manifest entry for user04 above. That is a weird looking password right? Storing a password as plaintext in a file on a server is a huge security risk.  Puppet won't allow it and that's why you weren't able to log in as user06 using password "user06".

Not even root should be able to see a user's password.  And even if the user changes their password right away it is still a huge security risk to have an initial password stored in plaintext.  We need a way to store an encoded password.  Encoded so that nobody would be able to decipher what the password is.

On your virtual machine look at how your own password was stored on the system by looking at the "shadow" file:

```
sudo cat /etc/shadow
```

Look at the line for your user.  Here is Joe's on the server he was using for this lab:

```
jaxberg:$6$zgBbxbZ58mEN496H$0UhU7r9gSEjX4BflSXUEs8mxi15udWZaZXME1MYnc7plmtbmFvlmiFhKj3dmtpWT1vO/88N12DbwdfrUj7yDY.:19674:0:99999:7:::
```

Passwords are stored on the system by first "hashing" them.  In other words, running them through a one-way hash function.

Read about Hash Functions here: [https://csrc.nist.gov/projects/hash-functionsLinks to an external site.](https://csrc.nist.gov/projects/hash-functions)

Hash functions are not "reversible" - when data is ran through a hash-function and we get the resulting hash - it is impossible to go the other direction.  We can't take a hash value and run it through some other function to get the original data. Hash functions make that impossible.

Thus nobody who has access to view the Hash of my password above would be able "reverse engineer it" to determine what it was.  So go ahead and look at the Hash of my password above.  Here I'll put it right here for you instead and in bold. Here is the hash of my password:

**$6$zgBbxbZ58mEN496H$0UhU7r9gSEjX4BflSXUEs8mxi15udWZaZXME1MYnc7plmtbmFvlmiFhKj3dmtpWT1vO/88N12DbwdfrUj7yDY**

You'll never be able to "work in reverse" to figure out what my password actually is. When I attempt to log into the server, I put in my password, that password is then ran through a hash function (on Ubuntu it is usually a "salted" SHA-512 hash function).  That hashed value is then compared to the one in /etc/shadow.  If they match, then I will be allowed in.

Hash functions are a fundamental tool in security and cryptography.

Update user06 so that their password works. Again use user04 as your guide.

Use this command on Ubuntu to generate a SHA-512 hash:

```
openssl passwd -6 -salt xyz <thepasswordyouwanttohash>
```

Don't run this command on Mac or Windows, run it on your Ubuntu server.

For example, to hash the password "user06":

```
openssl passwd -6 -salt xyz user06
$6$xyz$0RT6mRekQHKdXyWm/wFA06pcoh9KiH9HgdzELyXsmHKHGV6/h6VnAs44BLlVCXvMvi4Ju9c6VAeTMK3.4TjLm1
```
The long string of characters is the SHA-512 hash of the characters "user06"

Put the hash value in the Puppet manifest as the password for user06.

Have Puppet apply the manifest.

```
sudo puppet apply inet4031-manage-users.pp
```

Now try to login to the server at user06.   It should work if you use password "user06"

If you logged in successfully, what happened? Did you log in as expected or does something still seem weird?

Since user06 also does not have either of these two options set:

- shell
- managehome

When you logged in as user06 you "landed" in the "Shell" (sh) rather than the BASH Shell.

user06 does not have the option set to specify a shell, so it defaulted to the simple UNIX "Shell". (there are lots of shells)

You probably also got an error that the user's home directory of /home/user06 could not be found.  That is because user06 didn't have the "managehome" option set.  So it was never created.

Fix these two items.

Apply the manifest and make sure user06 works as expected.

**QUESTION 2:**

Add an answer to your document about what "managehome" does.

## Step 4: Add Users user05 and user 07 to the Manifest

In this step we are going to add TWO more users for the puppet file.

The end goal of this step is to have a manifest so that Puppet adds the same users to the system that we did in Assignment 9 Part 2 using the Python Script.

The input file from Lab 4 contained a list of users and their groups to be added to the system:

user04:pass04:Last04:First04:group01
user05:pass05:Last05:First05:group02
user06:pass06:Last06:First06:group01,group02
user07:pass07:Last07:First07:-

The manifest should define users: user04, user05, user06, user07

user04 and user06 were added to the system in Step 2 above. 

Add Puppet code to the manifest file so that user05 and user07 get added to the system as well.

Complete the sample code so that user05 and user07 are added to the system.  Make sure they are configured hashed passwords, set a default shell, and that Puppet creates a home directory for each.

 

**SUBMISSION ITEM 4:**

Add the following to your document:

The contents of your WORKING inet4031-manage-users.pp file.

The contents of /etc/password showing the users were created with the proper group assignments.
 

### End of Part 2