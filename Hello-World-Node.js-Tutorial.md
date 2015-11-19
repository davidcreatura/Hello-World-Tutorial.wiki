# Building a “Hello World” Node.js app with Node and Express

Node.js and Express are two applications that are currently disrupting the development world, as developers and businesses are flocking to the tech. The practical benefits of deploying them are already being seen as businesses are cutting down on the number of server’s they utilize and are experiencing faster page load times. As a result, businesses and customers are both benefitting, meaning Node.js and Express’ utilization will continue to be even more prevalent tools in development. We’ve put together an easy “Hello World” tutorial using Node.js and Express to make sure you can experience their benefits first hand.

Setting up a directory and downloading Express
----------------------------------------------------------------

Once you have downloaded [Node.js] (node.js) you are ready to begin the process. Initially you will set up a directory to house your app using Terminal (OSX) or Command Prompt (Windows). For this app you can name it “*myapp*” for easy reference. Now that you have your “*myapp*” directory created, you will utilize the first bit of Node.js for the creation of your application using “npm”, or “Node Package Manager”.

Input “*npm init*”, which will prompt you to input information on the app that you are building. Here you can edit the name of the app, the version, a description, and most importantly the “entry point”. The entry point dictates the moment the “Hello World” app will take control from the operating system. In the case of your app, you want to label it “*app.js*”.

Once the entry point has been defined, the next step is to download Express. The functionality of NPM has made this easy, simply input: *npm install express --save*.
 
Add the code
-----------------

Now that your directory has been set up and Express has been installed, the next step is to include the code to make sure your app functions properly and you can show the world you have successfully built your first Node.js app.

In your “*myapp*” directory, create a file named “app.js”. Next, open whatever text editor you work with and open up the newly created file. Once the file is open, paste the following code:

```
var express = require('express');
var app = express();

app.get('/', function (req, res) {
  res.send('Hello World!');
});

var server = app.listen(3000, function () {
  var host = server.address().address;
  var port = server.address().port;

  console.log('Example app listening at http://%s:%s', host, port);
});
```
Once the code has been inputted, be sure to save it so you can test it.

Test your app
-------------------

Now that the code has been added to the app, you can now test it and see “Hello World”. Using either Terminal or Command Prompt, simply type: *node app.js* 

Once you hit return after inputting the command, your app should be running. To test it, open a web browser and load [“http://localhost:3000/”] (http://localhost:3000/).

Awaiting you will be the friendly “Hello World” congratulating you on successfully building your first app using Node.js and Express!