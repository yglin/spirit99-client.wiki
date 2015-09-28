# Develop Diary

## 2015/09/28 - yglin

Start to write this diary because of a frustrating problem: 
* Use `grunt serve` to run develop server, everything works fine.
* Use `grunt serve:dist` to build distrbutable server and run it, I got this error from vendor.js

`Uncaught TypeError: (intermediate value)(intermediate value)(intermediate value)(...) is not a function`

It turned out to be one of my dependencies: **angular-promise-extras**, forgot to add semicolon at the end of its js file.

Using jshint on the file **bower_components/angular-promise-extras/angular-promise-extras.js** reveals this issue.

The quickest work-around is to put **angular-promise-extras** at the bottom of dependencies list, in bower.json. Thus when grunt creates vendor.js it will put **angular-promise-extras** at the end of vendor.js and the last missing semicolon won't be a problem.

But I decided to do some more, so I jshint **angular-promise-extras** and fixed all the syntax warning.

_OMG there is barely a single semicolon in that file, it's like too many semicolons would kill the author..._

Someday I'll report this issue to its author, someday...