:bookmark_tabs: Create your web hook.
* Open the Git Hub Organization.
* Click on _Settings>Webhooks>Add Webhook_

![](https://github.com/RahulMR42/GITHub-Branch-Protector/blob/main/wiki-images/add_webhook.PNG)

* Ensure to add the payload with the http forwarding address followed by the route.
```
example # http://c99a48fdfeb1.ngrok.io/repoevent
```

:triangular_flag_on_post:

* By default we are enabling webhook for all the events but you can customize and add it only for repo using the GIT HUB UI_Let me select individual events._ option.
* At this stage as the API is not started you will get 502 bad gatway errors on ngrok console. This can be discarded safely.
* Please read [ngrok official documentation](https://ngrok.com/docs) to know the limitations if you are using an opensource version to understand its limit/expiry time.