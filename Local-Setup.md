Notes about the Repo:  
It is a NodeJS Application using MongoDB. This means your development team will need to have NodeJS and MongoDB installed to view the code in a browser.  

I run Macs at home so basic set up (Note: I use Homebrew)  

     brew install node  
     brew install mongodb  
     mkdir -p /data/db  
     mongod #you may have to sudo this  

     ## new terminal window ##  
     mongo  
     use employee;  
     ## Copy and paste the contents of the /employee_directory/lib/create.sh file into the mongodb console. This will create database data to play with ##  

     ## new terminal window ##  
     git clone https://github.com/kylecarter/employee_directory.git  
     cd /yourpath/employee_directory  
     npm init #This will install all the node dependencies.  
     node app.js #this will start the application at localhost:3000  