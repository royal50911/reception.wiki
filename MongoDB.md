###What is MongoDB?  
MongoDB is an open-source document database that provides high performance, high availability, and automatic scaling.
Read more about it at http://mongodb.org

###Usage  
Receptional uses mongoDB to store all user, employee, company, and patient information through mLab's cloud database service.

###Configuration  
You can run your own database on your local machine.  
Follow the instructions here to install MongoDB:  
For Windows, https://docs.mongodb.org/master/tutorial/install-mongodb-on-windows/  
For Mac, https://docs.mongodb.org/master/tutorial/install-mongodb-on-os-x/  
For Ubuntu, https://docs.mongodb.org/master/tutorial/install-mongodb-on-ubuntu/  
For another release of Linux, find your machine at https://docs.mongodb.org/master/installation/  

Once you have installed MongoDB, add a blank .env file to project directory. Run `mongod` on the command line before running the project.  

If you want to use a database you can host, you can use a cloud database service such as mLab <http://mlab.com>, formerly known as MongoLab. Once you've created a database on a cloud service, add an environment variable called MONGOLAB_URL whose value is the link to the database.