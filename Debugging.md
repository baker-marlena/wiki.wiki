## Debugging workflow

#### Evaluate your code and what is wrong with it.
* When you encounter an error, answer these questions. 
	1. What makes you say your code isn't working?
	2. What did you expect your code to do?
	3. What did your code do instead and how do you know?

#### Read error messages.
* Stop and read what the error says. Error messages exist to give us information about what's wrong with our code. If you don't understand the error you're getting, google it and see if anyone else has come across it. (Hint: They have.)  
* Some places to look for error messages. 
  * Website in the browser: Developer Tools > Console 
  * Server running locally: Terminal tab where the server is running
  * Server on Heroku: from the directory you push to Heroku run `$ heroku logs --tail`

#### Clean up your console.
* Clear all the errors you can. You can’t assume that an error is unrelated. Remove them from the equation. 

#### Run your code often. (And develop locally)
* You won't know if a fix worked unless you try it. It costs nothing to save your file and refresh, or let nodemon/lite-server do it for you. 
* This is why it's ideal to work out the bugs in your app before you deploy. Testing changes locally is fast! 

#### Use logs to see what the obscured parts of your app are doing.
* Even down to making sure that your function is being called or your route is being hit, logs can tell you a lot about your code. All it takes is one undefined variable to break a whole feature, and you may have never known. 

#### Rule out parts of your app. 
* When you have a server and a database and a client side app with three libraries it can be difficult to tell where the bug lives. Follow the flow of data to see which piece isn't getting what it needs. 
* Use strings to label your logs! Once you have a few it becomes difficult to tell what is what. 

##### EX: form --> app --> server --> database
```
Make sure that you're capturing your form data first. 
If that checks out, make sure your fetch request is sending the right stuff. 
Then follow the trail to the server and make sure that your req.body is correct. 
If that's all good, then it's time to dig into your queries. 
```
#### Comment out code to isolate the problem. 
* As your code gets more complex there's more parts that can fail. Comment out code that may be affecting the problem feature bit by bit to pin point the problem line. 

## Errors are not the end of the world. Learn from them.
Debugging is not just a fact of life as a developer, it's a great way to understand code better. You can learn a lot about how your code works when you have to look past what you assumed was right and fix it. 

## Tips and Tricks
#### Unexpected bracket errors are a red flag.
* Syntax errors sometimes throw the wrong line number. Be sure to inspect the code around the error. 

#### Check the docs and see if they have an error reference.
* Common missteps will often be documented so that they are easy to fix. 

#### HTTP Codes.
* HTTP codes are a great way to let yourself know what's happening in your server. 
  * In your browser: Developer Tools > Network
  * In Postman: Response headers tab or the upper right corner of the response box.
  * Check what they mean here: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status

#### Use debugger.

## Debugging Unfamiliar Code

**Goal:** Be able to run and fix bugs in code you did not write and do not have much context for. 

#### Exercises

1. Javascript Examples (Ignore the screen recording)
	1. https://github.com/gSchool/finding-technical-information
1. Non-Javascript example
	1. Fork and clone this repo: https://github.com/gSchool/coursework-unfamiliar-environment
	1. Following the instructions in the Readme, fix the bugs in the repo.

## Resources

* http://blog.codeunion.io/2014/09/03/teaching-novices-how-to-debug-code/
* https://www.codementor.io/mattgoldspink/how-to-debug-code-efficiently-and-effectively-du107u9jh
