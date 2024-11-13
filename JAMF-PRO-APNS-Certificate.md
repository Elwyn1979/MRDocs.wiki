You will get notifications in JAMF Pro one month before the certificate is due to expire. It is very important not to let the certificate expire as this would cause all devices to lose communication with JAMF Pro and need to be reenrolled again.
There are two parts to the procedure:


APNS Certificate Renewal Process
Go to Settings > Global Management > Push Certificates
<p align="center">
  <img src="https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Apple/Screenshot 2020-03-25 at 10.02.06.png"/>
</p
Select the MDM Push Notification Certificate and double-check the expiration date
<p align="center">
  <img src="https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Apple/Screenshot 2020-03-25 at 10.02.31.png"/>
</p
Click on Renew
<p align="center">
  <img src="https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Apple/Screenshot 2020-03-25 at 10.02.52.png"/>
</p
Select Download signed CSR from Jamf Nation
<p align="center">
  <img src="https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Apple/Screenshot 2020-03-25 at 10.03.09.png"/>
</p
Enter your Jamf Nation credentials with access to our assets
<p align="center">
  <img src="https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Apple/Screenshot 2020-03-25 at 10.03.52.png"/>
</p
Download the signed CSR PLIST file (JAMFSignedCSR.plist)
<p align="center">
  <img src="https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Apple/Screenshot 2020-03-25 at 10.04.08.png"/>
</p
Go to https://identity.apple.com/pushcert and log in with the correct account: [macmanagement@skyscanner.net](mailto:macmanagement@skyscanner.net) (details in LastPass)
In the list of certificates, find the right certificate for the server (Prod or Testlab) and click on Renew
<p align="center">
  <img src="https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Apple/Screenshot 2020-03-25 at 10.05.20.png"/>
</p
Upload the Signed CSR Plist file
<p align="center">
  <img src="https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Apple/Screenshot 2020-03-25 at 10.07.54.png"/>
</p
If everything goes well, the certificate will be renewed and you will be able to download the Certificate (MDM_ JAMF Software, LLC_Certificate.pem)
<p align="center">
  <img src="https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Apple/Screenshot 2020-03-25 at 10.08.10.png"/>
</p
Go back to JAMF and click Next
Upload the certificate
You will get a confirmation message that the certificate has been properly renewed. Click Done.
You can verify the new expiration date
<p align="center">
  <img src="https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Apple/Screenshot 2020-03-25 at 10.09.08.png"/>
</p
Test it's working fine by sending an MDM command to a device and ensuring it syncs/completes.