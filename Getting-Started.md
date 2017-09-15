# Deploying to Force.com
TODO - Need to convert to SFDX

# Deploying to Heroku
* Install the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)
* Ensure you have a verified Heroku account, with billing details
    * This app relies on the [CloudAmqp add-on](https://elements.heroku.com/addons/cloudamqp).
    * Although this is free, Heroku requires verified accounts to provision dynos
* Open the command line at the project root, and run the following commands:
    * Replace df17-heroku-compute with your own app name
    * This will create a new Heroku App, deploy the Node.js app and start a web and worker dyno
    
            cd heroku
            git init
            heroku apps:create df17-heroku-compute
            heroku git:remote -a df17-heroku-compute
            git add .
            git commit
            git push heroku master
            heroku addons:create cloudamqp:lemur
            heroku ps:scale web=1 worker=1
    
# Connecting Force.com and your Heroku App
* Edit the HerokuPrimes Named Credential endpoint to your own Heroku App endpoint