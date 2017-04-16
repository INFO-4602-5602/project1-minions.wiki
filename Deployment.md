## Deployment

Please follow [this](http://vladikk.com/2013/09/12/serving-flask-with-nginx-on-ubuntu/) and [this](https://serverfault.com/questions/775965/wiring-uwsgi-to-work-with-django-and-nginx-on-ubuntu-16-04) link to deploy the application on AWS. 


## Important points to consider
1. Remember to use the correct **virtualenv** and install all requirements under the correct virtual environment
2. Remember to create the uwsgi.services file
3. Remember to change the permission for the sock file from root to www-data
