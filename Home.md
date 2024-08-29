![](https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Nudge.png)

<p align="center">
  <img src="[https://github.com/waldyr/Sublime-Installer/blob/master/sublime_text.png?raw=true" alt="Sublime's custom image"](https://github.com/Elwyn1979/MRDocs/blob/main/Wiki_images/Nudge.png)/>
</p>

eNudge is a [multi-linguistic](https://github.com/macadmins/nudge#localization) application, offering [custom user deferrals](https://github.com/macadmins/nudge/wiki/User-Deferrals), which strongly encourages macOS updates. Written in Swift 5.5 and SwiftUI 5.2, Nudge is compatible with macOS Big Sur 11 and later. Our aim is to use Nudge in conjunction with Jamf Pro to help us keep our Mac fleet updated.

Before you start a new update release process check how many deferrals you have left!

Add these Smart Groups to your Jamf Dashboard: Nudge Deferrals & Nudge - macOS version XX.X
Ideally the numbers in the smart group should be low if not 0. Anyone in this group when a new update is release will still have deferrals remaining. 

As the process gets the local username and some people might be logged in as root this will cause the policy to fail. Check the policy and FLUSH ALL ERRORS reduce the numbers.

* We now need to set the deferral reset, name the smart group to match the version.
* Login to Jamf > Computers > Smart groups > Nudge - macOS version 13.4.1 (latest version)
* Set > CRITERIA > Operating System Version > OPERATOR > is > VALUE > 13.4.1  (latest version)

* Login to Jamf > Computers > Policies > Nudge - Deferral reset
* Select the Logs icon in the bottom right
* Now Flush All

* Login to Jamf > Computers > Configuration profiles > Nudge - macOS configuration
* Select > Application & Custom Settings > External Applications

* Within the payload find the subhead > osVersionRequirements
* Change > requiredMinimumOSVersion > 13.4.1 (latest version)
* Change > requiredInstallationDate > 2023-07-07T16:00:00 (should always be on Friday )
* Save and chooses Distribute to All