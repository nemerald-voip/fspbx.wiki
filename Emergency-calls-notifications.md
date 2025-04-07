To enable the notification service, copy the config and then start the service. 

```
cp /var/www/fspbx/install/fs-esl-listener-emergency.conf /etc/supervisor/conf.d/fs-esl-listener-emergency.conf
sudo supervisorctl reread && sudo supervisorctl update
sudo supervisorctl start fs-esl-listener-emergency
```