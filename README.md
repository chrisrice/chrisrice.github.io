### Current development setup:

#### Data to be stored in NFC URI field:

https://chrisrice.github.io/device?apName=Wispr-E44D05&password=gobadgers

#### Content of JSON required in /root/.well-known/apple-app-site-association

    {
      "applinks": {
        "apps": [],
        "details": [
          {
            "appID": "2WXX6VUQUJ.com.WiscMed.WisprApp",
            "paths": ["/device*"]
          },
          {
            "appID": "Z5GXLHSZ6G.com.MPR.WisprApp",
            "paths": ["/device*"]
          }
         ]
      }
    }

#### Content of /root/device/Index.html 
Which will be the "fallback" if the iPhone can't
load the app. the below launches the instagram page in the app store, to be replaced
with our app store page.

    <!DOCTYPE html> 
    <html lang="en"> 
      <head> 
        <meta charset="utf-8"> 
        <meta name="viewport" content="width=device-width, initial-scale=1"> 
        <title>Wispr</title> 
      </head> 
      <body> 
        <p>Opening Wispr…</p> 
    
        <!--
        <p><a id="store"href="https://apps.apple.com/app/idYOURAPPID">Get Wispr on the App Store</a></p> 
        -->
        <p><a id="store"href="https://apps.apple.com/us/app/instagram/id389801252">Get Wispr on the App Store</a></p> 
        <script> 
          // Forward to the App Store. (Replace with your real App Store URL/ID.)
          window.location.replace("https://apps.apple.com/us/app/instagram/id389801252");
          // window.location.replace("https://apps.apple.com/app/idYOURAPPID"); 
        </script> 
      </body> 
    </html>

#### Important Notes 
* See SceneDelegate.swift, "scene" functions for code that handles the incoming APName and password parameters.
* The first appID (team 2WXX6VUQUJ, bundle com.WiscMed.WisprApp) is the TestFlight / App Store build. The second is the older development build, kept so diawi / Xcode installs still open from the tag.
* The app also requires the "Associated Domains" capability, configured with the domain "applinks:chrisrice.github.io" (no "?mode=developer", which only works on development-signed builds). See target settings, Signing and Capabilities for this config
* GitHub Pages serves this file as application/octet-stream, but Apple's CDN accepts it: https://app-site-association.cdn-apple.com/a/v1/chrisrice.github.io shows what Apple currently has cached (it refreshes about hourly). Devices read it from Apple's CDN when the app is installed.
