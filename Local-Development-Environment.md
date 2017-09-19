# Required programs
1. [Node.js LTS](https://nodejs.org/en/)
    1. This should also install npm
1. [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)
1. [RabbitMQ](https://www.rabbitmq.com/download.html)

# Recommended programs
1. [VSCode](https://code.visualstudio.com/)
1. [Postman](https://www.getpostman.com/)

# Running locally
1. Open the root folder in VisualStudio Code
1. Start your RabbitMQ server: `rabbitmq-server`
1. Start the web application
    1. Through the terminal using `node ./src/lib/web.js`
    1. Through the VSCode debugger using the **Debug Web** launch config
1. Start the worker application
    1. Through the terminal using `node ./src/lib/worker.js`
    1. Through the VSCode debugger using the **Debug Worker** launch config
1. Send an HTTP request to the web application
    1. Create an active session in Salesforce, and get the current Session ID and Salesforce Base URL.
        1. Run the following commands in developer console to log these out
        
                System.assert(false, UserInfo.getSessionId());
                System.assert(false, Url.getSalesforceBaseUrl().toExternalForm());
    1. Send an HTTP Post request to localhost:8080/primes, with the following header/body
        1. Substitute your own session ID in the Authorization header
        1. Substitute your own Salesforce URL in the Referer header

                POST /primes HTTP/1.1
                Host: localhost:8080
                Content-Type: application/json
                Authorization: Bearer 00D7F000001ub3P!AQ0AQGbjAyipuE.7XtaQckLndPJCLxlN8ip6DTfs8Z01HgNY_laAgfnZmPy698dzGVZF3KVXljezxxyMHJRgwVKBi4AGaGro
                Referer: https://java-innovation-2118-dev-ed.my.salesforce.com
                Cache-Control: no-cache
                
                {
                	"count": 1000,
                	"currentMax": 7919
                }
