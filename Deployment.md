# Deploying to Force.com
This project is built using [Salesforce DX](https://www.salesforce.com/products/platform/products/salesforce-dx/).

1. If you don't have the SFDX CLI...
	1. Download it [here](https://developer.salesforce.com/tools/sfdxcli)
1. Sign up for a Dev Hub trial
	1. Complete the form on the [sign up page](https://developer.salesforce.com/promotions/orgs/dx-signup)
	1. Note. The org will expire in 30 days
1. Open the command line and navigate to the root folder of this project
	1. Authorize the Dev Hub:
		1. `sfdx force:auth:web:login`
		1. Enter username and password
		1. Press allow when prompted to allow access to 'Global Connected App'
1. Create a scratch org:
	1. `sfdx force:org:create -f config/project-scratch-def.json -a df17-heroku-compute`
1. Push source to scratch org:
	1. `sfdx force:source:push -u df17-heroku-compute`
1. Assign yourself the Primes permission set:
	1. `sfdx force:user:permset:assign -n Primes -u df17-heroku-compute`
1. Launch the scratch org in a browser:
	1. `sfdx force:org:open -u df17-heroku-compute`

# Deploying to Heroku
1. Install the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)
1. Ensure you have a verified Heroku account, with billing details
    1. This app relies on the [CloudAmqp add-on](https://elements.heroku.com/addons/cloudamqp).
    1. Although this is free, Heroku requires verified accounts to provision dynos
1. Open the command line at the project root, and run the following commands:
    1. Replace df17-heroku-compute with your own app name
    1. This will create a new Heroku App, deploy the Node.js app and start a web and worker dyno
    
            cd heroku
            git init
            heroku apps:create df17-heroku-compute
            heroku git:remote -a df17-heroku-compute
            git add .
            git commit
            git push heroku master
            heroku config:set DEBUG=*
            heroku addons:create cloudamqp:lemur
            heroku ps:scale web=1 worker=1

# Connecting Force.com and your Heroku App
1. Edit the HerokuPrimes Named Credential endpoint to your own Heroku App endpoint