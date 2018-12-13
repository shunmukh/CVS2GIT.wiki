Welcome to the CVS2GIT wiki!

# Requirements 
#   
  * install cvs script or cvs exe file
    mac - brew install cvs (This will install cvs into system)
  * python2 (any version) is required
  * Access to CVSROOT folder (CVS Repository access is required)

# Execute below steps one by one 
#
   
Step 1: 

    * python2 cvs2git --options=cvs2git-example.options

Step2:

    * create a git repo and execute the next command (git init)
    * cat ../cvs2svn-tmp/git-blob.dat ../cvs2svn-tmp/git-dump.dat | git fast-import
Step3:

    *verify commits using gitk -all
Step4:

    *push to remote  
 
   #References

http://www.cs.brandeis.edu/~guru/cvs.html

https://www.mcs.anl.gov/~jacob/cvs2svn/cvs2git.html

https://git-scm.com/docs/git-fast-import

https://git-scm.com/book/en/v2/Getting-Started-Git-Basics