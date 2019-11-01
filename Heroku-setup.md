Install heroku through the command line:
$brew install heroku/brew/heroku

sign in to heroku by creating an account and typing
$heroku login on your terminal following propmts.

initialize git repo on your github.
$heroku git:remote -a  "

git clone https://github.com/heroku/node-js-getting-started.git
$cd node-js-getting-started

deploy heroku app:
$heroku create

push to master:
$git push heroku master

$heroku ps:scale web=1
$heroku open

$heroku logs --tail

and then stop with control +C
