

To use this repo locally you need to follow serveral steps.

1.) Install [Serverless framework](https://serverless.com) 
``` bash
$ npm install serverless -g
```

2.) Set up your serverless credentials by Sign in to AWS [console](https://aws.amazon.com/console/)

    2.1) Go to your AWS account overview  
    2.2) Account menu in the upper-right (has your name on it)  
    2.3) sub-menu: Security Credentials  
    2.4) Copy <Access Key ID>  
    2.5) Copy <Secret Access Key>  
    2.6) Run on terminal
  ``` bash
  $ serverless config credentials --provider aws --key <Access Key ID> --secret <Secret Access Key> 
  ``` 

3.) Clone this repository
``` bash
$ git clone git@github.com:MangaSeed/serverless-demo-api-expressjs.git
```

4.) Go to the root project directory then do npm install
``` bash
$ cd serverless-demo-api-expressjs
```
``` bash
$ npm install
```

5.) Configure .env and config.ts  

      - duplicate sample.env then rename to .env
        fill up the following
      -------------------------------------------------
      ENVIRONMENT=development
      # TABLES
      NOTES_TABLE=dev-notes
      -------------------------------------------------


     - configure <root project directory>/config/index.ts
       if missing duplicate sample.index.ts then rename to index.ts 
       on the same directory

6.) Setup a [Docker](https://docs.docker.com/) environment. Make sure you install Docker in  
    your local computer, and then run the following command:  

    $ docker pull lambci/lambda
   
7.) Initialize the DynamoDB plugin run in project root directory

    $ sls dynamodb install  

Now you can run test script

    $ npm test

if success all, you can now deploy by running

    $ sls deploy  

**NOTES:**  
If error occurred please make sure you have jre ver. 6.x and up installed  
and JAVA HOME path is properly set. It's a requirement for dynamodb local   