TODO: Expand this page.

## Beanstalk

## Heroku

Install the Heroku command line tool:
https://devcenter.heroku.com/articles/heroku-command-line

Login and create a Heroku app:
```bash
heroku login
cd your-app-dir
heroku create
```
This will give you a Heroku app name like: `sleepy-meadow-81798`

Now you can deploy a WAR file to this Heroku application.

If your app requires reading any environment variables to operate, 
you can set them in your application settings:

https://dashboard.heroku.com/apps/sleepy-meadow-81798/settings

under "Reveal Config Vars"

Here is a sample boot task to build a WAR file in the "target" directory:

```clojure
(deftask make-war
  "Build a war for deployment"
  []
  (comp (hoplon)
        (cljs :optimizations :advanced)
        (uber :as-jars true)
        (web :serve 'your-app.handler/app)
        (war)
        (target :dir #{"target"})))
```

Install Heroku CLI deploy: https://github.com/heroku/heroku-cli-deploy

```bash
heroku plugins:install heroku-cli-deploy
```

Then deploy your app:

```bash
heroku deploy:war <path_to_war_file> --app <app_name>
# With example variables:
heroku deploy:war ./target/project.war --app sleepy-meadow-81798
```

References:
[hoplon-castra-template](
https://github.com/tailrecursion/hoplon-castra-template/tree/e7a32bc3aaf5359f95f2b4e001c2767f050fd1c7/src/leiningen/new/hoplon_castra)


## Docker

## Firebase Hosting
