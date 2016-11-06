Welcome to the ksnip wiki!

**Drawing straight lines**  
Straight lines can be draw by holding the `shift key`, clicking and pulling (dragging) lines:
 
![Straight lines](http://i.imgur.com/2yWVZ4K.png)



**Cropping Image**  
Crop function is available from `Edit -> Crop` or by using the shortcut `shift + C`. The crop function can be closed by pressing `Esc` and the crop selection can be confirmed by pressing `Enter`. 

![Crop Image](http://i.imgur.com/hOsXxdx.png)

**Uploading to Imgur**  
Ksnip provides the option to upload images to the file hosting site imgur.com. By default you can upload images in anonymous mode by selecting `File -> Upload`. When the upload was successful the image on imgur.com will be opened in the default browser. 

If you want all your screen shots to be uploaded to your imgur account, some additional steps are required. As ksnip is open source, sharing a unique client-id and client-secret would not be very secure and could potentially open the possibility for someone to get access to your imgur account without you allowing it. Therefor you must provide your own client-id and client-secret by registering a client, that can be done here: [Register Imgur Client](https://api.imgur.com/oauth2/addclient)  

In the window that opens you only need to provide following three parameters, the name and email address is up to you:

![Client Registration on Imgur](http://imgur.com/4UQmLHG.png)

After submitting your request, you should see following page with the client-id and client-secret:

![Imgur Client-id and client-secret](http://imgur.com/8alfbpK.png)

Now let's hop to ksnip and open the settings window by selecting `Options -> Settings`, and when it's open, select `Imgur Uploader` on the left side in the list view. Here you see three text boxes of which the first two are of interest for us. Enter the client-id and client-secret in the appropriate window after which the "Get PIN" button should become available, click on it:

![Ksnip settings](http://imgur.com/aml5ikt.png)

Clicking on "Get PIN" opens up the authorization page on imgur for your account, here you need to allow ksnip to access your account. 

![Imgur Authorization ](http://imgur.com/VQ5COt8.png)

If you click here on allow you will get a one-time PIN that you need to copy:

![One-time PIN](http://imgur.com/nMqom3n.png)

Now with the copied PIN, let's go back to ksnip, we're almost done. Open the settings windiow in case it was closed meanwhile `Options -> Settings`, past the PIN in the appropriate window, the "Get Token" button should become available, click on it to request a token:

![Ksnip settings, pin](http://imgur.com/fiWHica.png) 

After you have clicked "Get Token" the PIN Text box should be cleared and your Imgur Username should appear next to the username label, if yes, you're done and good to go. 

![Setting up ksnip done](http://i.imgur.com/XT6nwnd.png)

All future updates will go to your account expect if you select `Force anonymous upload` in the `Imgur Uploader` settings, in which case all images will be uploaded anonymously. 