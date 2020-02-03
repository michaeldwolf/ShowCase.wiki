

Deliverable 1.  Provide a screenshot similar to the one below (note, network your centos box any way you want and browse to it with any port you choose including 80).
![](https://drive.google.com/uc?export=view&id=1hC2Odj6WxDmSMAnS7fapezYRK_b4kqnj)

Deliverable 2.  What is the domain for the sshd process? Take a screenshot with that domain highlighted.
![](https://drive.google.com/uc?export=view&id=1hpb3mCcqWL1sqTjF8ZQjTrFB3Q_JUTJt)
Deliverable 3.  What is the selinux type for /var/www/html/index.html?  Take a screenshot with that type highlighted

![](https://drive.google.com/uc?export=view&id=1cJkehx5TYyW9SI5x2NB3SWL-BROct0cV)


Deliverable 4.  Provide a screenshot similar to the one below

![](https://drive.google.com/uc?export=view&id=15Wv8Ga2sHGnB4qVeCQuduqgPNxsaPat4)Deliverable 5.  What was it?  Based upon the copy operation, what can you conclude happens during a copy?

Copy keeps the original permissions of the file
![](https://drive.google.com/uc?export=view&id=1j1loaDqlfkjrMNMQCdWSSlvpVxdSG-sO)Deliverable 6.  What is the selinux type associated with your moved file?  What happens to the selinux context when you move a file.

 The context is the root home folder. Thus when the apache user tries to access the file they do not have the proper permissions.
![](https://drive.google.com/uc?export=view&id=1JlEPQ_PivW74kDLnlzKgmCL_jsDr5TqH)Deliverable 7:  Examine /var/log/audit/audit.log for any reference to the unfortunate file.  What did you find?  
Provide a screenshot of the relevant log entry.
Make the fix using restorecon (might google this)
Provide another screenshot showing a successful browsing session to the file similar to this:
![](https://drive.google.com/uc?export=view&id=1mduQwQ-a7MI5PuF5lERSzq5YDa8pwuwr)https://drive.google.com/uc?export=view&id=1-29KeeFsZD11e45c_Mh9RlHXtJA48g80





Deliverable 8.  Provide a screenshot similar to the one below that shows an index page served from the the home directory of regularuser.  Make sure to capture the directory and file permissions as well as current SELinux Enforcement, these changes should survive a reboot.
![](https://drive.google.com/uc?export=view&id=1JgHMd0iYdDKswB0WKJadmGrPUSLNFCg4)![](https://drive.google.com/uc?export=view&id=1-29KeeFsZD11e45c_Mh9RlHXtJA48g80)
Deliverable 9.  Provide screenshots showing the selinux audit log entries associated with your attempt.  Also include evidence showing the changed port, make sure you have an active SSH connection.
![](https://drive.google.com/uc?export=view&id=1sm7Y_VfWE7OHNsn8kipYV1a4WwrG5FgT)

Deliverable 10:  Screenshot showing the selinux error in audit.log.  See if you can find at least two denied messages such as these (note 1003 shows the link between the event and regular user:
![](https://drive.google.com/uc?export=view&id=1jS_TmjGJ2KOsAkmmStYdqT6VaRldBI78)

Deliverable 11.  Find a log entry that shows that SELinux prevented the execution of the script.
![](https://drive.google.com/uc?export=view&id=1P4VDlwFFnwaWObXOXKS0GsB9pvA59FLo)
Deliverable 12.  Provide a screenshot that shows the PERM_SUDOERS error
![](https://drive.google.com/uc?export=view&id=1wOQJVIW3A9rfHHdf7V292-Q8o0zuKdTp)