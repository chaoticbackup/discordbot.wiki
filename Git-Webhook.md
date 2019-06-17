If you want the bot to auto update when receiving a push to master, one of the dev dependencies is git-auto-pull.

In your repositories settings, create a new webhook for the server address you are hosting on and use the 1337 port.

Make a file in ``.git/hooks/`` and paste in the following
```bash
while read oldrev newrev refname
do
    branch=$(git rev-parse --symbolic --abbrev-ref $refname)
    if [ "master" == "$branch" ]; then
        curl ip.of.the.machine:1337
    fi
done
```

Make sure port 1337 is open for tcp (on aws the payload is http), and then run:  
``npm run gitauto``

Go into the repository settings, then under "Webhooks" create a new Webhook with a payload of your server's url. 