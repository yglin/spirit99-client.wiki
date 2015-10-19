## 2015/10/19 - yglin

Use node-mysql's **PoolCluster** feature to solve "Too many connections" problem once for all, I hope so.

And thanks to **PoolCluster**'s capability to connect to different databases, actually it can even connect to different host as different user, I can now dynamically choose station's database during the process of routing requests, and finally I can use a single logic to handle requests against different stations.

I have 2 routing middlewares for 2 stations. 90% of their codes are exactly the same.
I can no longer stand it that whenever I modify the code I have to modify them both, it's so stupid and  unnecessary.

So I did a lot of work merge these 2 middlewares into single one, just recording the station in req.station, and get connection from a pre-configured pool, which is referred as "group" in PoolCluster.

Then I'm done, today I adapted myself to the DRY(Don't repeat yourself) principle.

I think I can live with my source code more longer.

## 2015/10/13 - yglin

I managed to make froala directly upload image files to my aws s3 bucket. At first the uploading process either hanged or just failed off after uploading finish. 

Then I found out I was uploading images to froala's own server, which means the _imageUploadToS3_ option never took effect. It's due to the asynchronous again, because I load the data needed for _imageUploadToS3_ in a $http get promise, and the option can not be set after froala initialized.

Then I faced the "invalid policy invalid simple-condition value must be a string" error responsed by AWS S3. 

The error and its solution is mentioned [here](http://www.bennadel.com/blog/2503-amazon-s3-form-post---invalid-policy-invalid-simple-condition-value-must-be-a-string.htm), but luckly I just missed the quote around _success_action_status_'s value.

After that fixed, uploading works like a charm~

Remind myself tomorrow: pull the froala editor out to form a separate set of template html and controller.

## 2015/10/13 - yglin

Hosted spirit99-server on AWS Elastic-Beanstalk, and hosted spirit99-client on AWS S3.

Fixed a bug that javascript crashes when attempting to delete selected server.

I reckon git very convenient when it put all neccessary files into .git folder. Thus when I want to do some dirty operations on a local working-copy(or copies), I'll just have to deal with the .git folder.

...ok, except for .gitignore

I need an UI for users to quickly pick their posts, or the posts they followed, or the posts they have comments.

## 2015/10/09 - yglin

Finish the feature of custom statistic buttons, although my code is more like a heap of hippos' shits.

I may added too many constraints on server implements, need some time to think it over again.

Next is to separate adding new post with opening post editor, and to figure out how to use **transformRequest** of $resource's actions.

I want to refactory the code, I really want to...

## 2015/10/07 - yglin

Done with server intro dialog. Add another server "localooxx" to the nuclear-waste node server, I should call it "spirit99-server" now since it holds actually 2 servers(nuclear-waste and localooxx).

My SP(can't help Starting all over to build the code Point) is going to limit-break. Now I have a prototype to show what this site got, it may be the time to sort all these features out and start over the design.

I'm going to design the interesting feature "custom statistics button", hope it will be a really fun ctionality.

## 2015/10/06 - yglin

Add more controls to user settings, include
* Mute/Unmute all sound fxs
* Button for setting up current map area as map home.
* Checkbox for toggling 'Auto open ListPosts when mouse over markers'

Start implementing intro dialog for server's introduciton.

Now I am going to take a shit and going to bed.

## 2015/10/05 - yglin

Forgot to write develop diary yesterday. It was a total chaos yesterday but in summary the data structure of 'nuclear-waste' was finally created on RDS.

Today as usual I did some delightful UI tinkerings, mostly on:
* Handling case when too many icons in server's iconSet.
* Adding user-settings panel in side-nav.

I wanted to add a button in user-settings, to clear all user data in local storage, but on second thoughts it's not neccessary since there is not so much data in local storage.

## 2015/10/02 - yglin

Use EB CLI to create the nuclear-waste-dev env over again, this time added RDS arguments to "eb create".
The creating process timed out but somehow the env seemed created successfully, and RDS is instanced, too.

I need a mysql administration interface for RDS, it's better can be embeded into the main node server.

## 2015/10/01 - yglin

I changed my mind about set up the express-admin on my EB. Actually I can always use other interfaces to administrate RDS, at least using mysql CLI, as long as I have access to RDS. So this thing is not so important now.

Fix an ancient bug that removed server can not be added back again. It's because the server is not really removed, it's just hid. Now I realized it was kind a stupid decision. If I don't give user an interface to get back those "hidden" servers, why should I keep them? So now the removed servers are really removed from local storage, flushed all the way into hell.

Moved the "Build icon objects" part in ygPost.assignIconObject() to ygServer.getSupportIconSet(). Before that, ygPost.assignIconObject() will build the icon object on demand, thus makes its code very disgusting. Now ygServer will build icon objects whenever selected server switched, ygPost just assign them to the posts.

Tried to create RDS on EB but ecountered a mystical problem, same as the one in [this thread](https://forums.aws.amazon.com/thread.jspa?messageID=674881&). Damn, stucked again.

## 2015/09/30 - yglin

Did some little tinkerings, added a button on headbar to trigger the posts-list, removed the search-pane in side menu because we only support searching by title now.

When user opens post view dialog, it now only read 'author' and 'context' from server, and won't read the second time once the post data has 'author' and 'context' in it. Yes this is for reducing unneccessary data-transfering.

Fix the bug that comments disappear and can not add new one.

Read the tutorial of [Deploying an Express Application to Elastic Beanstalk](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_nodejs_express.html) but didn't get it well. Frankly speaking after _step: To update your application with a database_, it's like "OK here is the example code, eat it you lazy ass brainless monkey developer can't even walk without a tutorial".

Found a framework [Express Admin](http://simov.github.io/express-admin/) which can easily launch a website with administrative interface for database. I'll try to get it running on EB tomorrow.

## 2015/09/29 - yglin

Tried to [host static website on Google Cloud Storage](https://cloud.google.com/storage/docs/website-configuration) but it seems that user has to register a domain first, then he/she can access hosted website.

[AWS S3](http://docs.aws.amazon.com/AmazonS3/latest/dev/WebsiteHosting.html) will give an url once the website is configured, more convenient to me, a lazy developer.

Then I spent a whole day doing lots of refactoring works, most because I hate the variable **ygUserPref.$storage.selectedServer** spreading all over my controllers and services, especially when there are too much $watches on it.

So I changed those part of codes to $watch **ygServer.selectedServer**, or just don't $watch. This solution makes more sense to me, and I guess it's more hierachical for services co-working with services.

***


## 2015/09/28 - yglin

Start to write this diary because of a frustrating problem: 
* Use `grunt serve` to run develop server, everything works fine.
* Use `grunt serve:dist` to build distrbutable server and run it, I got this error from vendor.js

`Uncaught TypeError: (intermediate value)(intermediate value)(intermediate value)(...) is not a function`

It turned out to be one of my dependencies: **angular-promise-extras**, forgot to add semicolon at the end of its js file.

Using jshint on the file **bower_components/angular-promise-extras/angular-promise-extras.js** reveals this issue.

The quickest work-around is to put **angular-promise-extras** at the bottom of dependencies list, in bower.json. Thus when grunt creates vendor.js it will put **angular-promise-extras** at the end of vendor.js and the last missing semicolon won't be a problem.

But I decided to do some more, so I jshint **angular-promise-extras** and fixed all the syntax warning.

_OMG there is barely a semicolon in that file, it's like too many semicolons would kill the author..._ 

Someday I'll report this issue to its author, someday...