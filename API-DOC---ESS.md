APIs Doc


## ESS Api Docs:  

End Point: */track*  
Method: *Post*  
Headers: requestId: string  
URL QA: http://farmrise-MobileApp-elb-Test-1179244592.us-east-1.elb.amazonaws.com:8048/track  
URL Stage: http://farmrise-esservice-elb-stage-660243032.us-east-1.elb.amazonaws.com/track 
```
Body: Array of {
   userId: String,
   messageId: String, 
   originalTimestamp: datestring,
   context: json Map,
   properties: json map
}
```
Example:  
```
Post Request:
Header: requestId: 322323, content-type: application/json
Body:
[
  {
    "userId": "4535-sdw3-323-sd",
    "messageId": "dsfts4s3r4x",
    "originalTimestamp": ""
    "context": {
      "app": {
        "build": 41,
        "name": "FarmRise",
        "namespace": "com.climate.farmrise",
        "version": "2.12.0"
      },
      "library": {
        "name": "analytics-android",
        "versionName": "2.5.3-SNAPSHOT",
        "version": 253
      },
      "traits": {
        "anonymousId": "057b7364-6b63-42d6-84ff-7ac20416bd2d",
        "userId": "d275c1db-34ec-4552-b8fb-d9900e80423b"
      },
      "os": {
        "name": "REL",
        "sdk": 28,
        "version": "9"
      },
      "timezone": "Asia/Kolkata",
      "screen": {
        "densityDpi": 440,
        "densityBucket": "unknown",
        "scaledDensity": 2.75,
        "density": 2.75,
        "width": 1080,
        "height": 2131
      },
      "userAgent": "Dalvik/2.1.0 (Linux; U; Android 9; Redmi Note 7 Pro MIUI/V11.0.9.0.PFHINXM)",
      "locale": "en-IN",
      "device": {
        "adTrackingEnabled": null,
        "name": "violet",
        "advertisingId": "f776f902-cdec-4af0-9de0-c8be6d92f2a1",
        "model": "Redmi Note 7 Pro",
        "id": "d90900a93e48f84b",
        "brand": "xiaomi",
        "manufacturer": "Xiaomi"
      },
      "network": {
        "wifi": false,
        "carrier": "Idea - Be Safe",
        "bluetooth": false,
        "cellular": true
      }
    },
    "event": "app.farmrise.onboarding.screen.entered",
    "properties": {
      "screen_name": "pick_crops",
      "namespace": "app.farmrise.onboarding",
      "screen": "onboarding",
      "taxonomy_version": "v2"
    }
  }
]
```

Response: 
```
status: 200,
body: success/failure
```