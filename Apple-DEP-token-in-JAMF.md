# Create an Automated Device Enrollment instance

* In Jamf Pro, click Settings in the sidebar  
* Click Automated Device Enrollment in the Global section 
* Click New 
* Enter a display name 
* Click Upload Server Token File and select the downloaded server token file (.p7m) 
* Click Save 
 

# Renewing an Automated Device Enrollment Server Token

* Log in to Jamf Now.
* Click Auto-Enrollment.
* Click Renew.
* Click Open Apple Business Manager or Open Apple School Manager.
* In Apple Business Manager or Apple School Manager:
* Click your account name in the lower-left corner, and then select "Preferences" from the pop-up menu.
* Select your server name listed under Your MDM Servers.
* Click Download MDM Server Token.
* Click Download MDM Server Token on the pop-up window and save to your computer.
* Navigate back to Jamf Now and click Next until you reach "Upload Server Token".
* Drag and drop the downloaded token, or click browse to select the new token from your directory.
<p align="center">
  <img src="https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Apple/UploadServerToken.png"/>
</p


* Click Done.

Your server token has been renewed, and you will see a new expiration date displayed for your server token.

# Generating a New Public Key When Renewing an Automated Device Enrollment Server Token

Typically, you can renew your Automated Device Enrollment server token without downloading a new public key (.pem). If you need Jamf Now to generate a new public key, you must upload it to either Apple Business Manager or Apple School Manager before downloading your server token. Jamf Now only recognizes a server token associated with the most recently downloaded token key.

* Log in to Jamf Now.
* Click Auto-Enrollment.
* Click Renew.
* Click the Need a public key pop-up menu.
* Click Generate a new public key.
* Click the MDM-Token-Public-Key.pem button to download the new public key.
* Log in to Apple Business Manager or Apple School Manager.
* Click your account name > Preferences > MDM Server Assignment.
* Under Your MDM Servers, click your existing Jamf Now MDM server.
* Click Edit.
* Under MDM Server Settings, click the Upload New button.
* Select the public key file (.pem) you downloaded in step four.
* Click Done.
* Click Download MDM Server Token.
* The server token file extension is .p7m.

* Return to Jamf Now and click Next.
* Drag and drop or click browse to upload your server token (.p7m).
* Click Done.
If you are unable to renew the Automated Device Enrollment server token, contact Jamf Now Support at support@jamfnow.com.