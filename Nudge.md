<p align="center">
  <img src="https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Nudge/Nudge.png"/>
</p>

eNudge is a [multi-linguistic](https://github.com/macadmins/nudge#localization) application, offering [custom user deferrals](https://github.com/macadmins/nudge/wiki/User-Deferrals), which strongly encourages macOS updates. Written in Swift 5.5 and SwiftUI 5.2, Nudge is compatible with macOS Big Sur 11 and later. We aim to use Nudge with Jamf Pro to help us update our Mac fleet.



Add these Smart Groups to your Jamf Dashboard: Nudge Deferrals (macOS Name) & Nudge deferral reset - (version macOS Name )

<p align="center">
  <img src="https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Nudge/Nudge reset and deferrals.png"/>
</p

Before you start a new update release process, check how many deferrals you have left!
Ideally, the smart group Nudge Deferrals (macOS Name) numbers should be 0. When a new update is released, anyone in this group will still have used deferrals. As the process gets the local username, some people might be logged in as root, which will cause the policy to fail. Check the policy and FLUSH ALL ERRORS to reduce the numbers.<br />

<br />
We must now set the deferral reset and name the smart group to match the version.<br />
* Login to Jamf > Computers > Smart groups > Nudge deferral reset - (version macOS Name) (latest version)<br />
* Set > CRITERIA > Operating System Version > OPERATOR > is > VALUE > 13.4.1  (latest version)<br />
<br />



<p align="center">
  <img src="https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Nudge/Deferral reset smart group.png"/>
</p

* Login to Jamf > Computers > Policies > Nudge - (macOS Name) Deferral reset
* Select the Logs icon in the bottom right
* Now Flush All
<br />
* Login to Jamf > Computers > Configuration profiles > Nudge - macOS Name minor updates<br />
* Select > Application & Custom Settings > External Applications<br />
<br />
<p align="center">
  <img src="https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Nudge/Nudge-JAMF configuration profile.png"/>
</p
<br />
* Within the payload, find the subhead > osVersionRequirements<br />
* Change > requiredMinimumOSVersion > 13.4.1 (latest version)<br />
* Change > requiredInstallationDate > 2023-07-07T16:00:00 (should always be on Friday)<br />

<br />


<p align="center">
  <img src="https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Nudge/Nudge-Jamf config profile configuration.png"/>
</p
<br />
* Save and choose Distribute to All <br />
<br />
<p align="center">
  <img src="https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Nudge/Nudge-JAMF Distribute to all.png"/>
</p



Version History: https://en.wikipedia.org/wiki/MacOS_version_history


# Troubleshooting
### Can’t quit the deadline window and button unresponsive 
* On the trackpad swipe 3 fingers up to move to a new desktop. Open activity monitor and force quit Nudge. Go to system settings and install the update.

### Manually clear the deferrals
* Open terminal and type this command 
* defaults delete ~/Library/Preferences/com.github.macadmins.Nudge.plist

### User has hit the deadline and needs to do some critical work.
* Exclude the user from the Nudge configuration profile.

### Update is not downloading from System settings
* This is a new apple bug caused by the configuration profile. Exclude the user from the configuration profile and then remove the exclusion.