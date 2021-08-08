**Request Method:** POST

**URL:** https://fcm.googleapis.com/fcm/send

**Request Headers:**
```
content-type:application/json
```
QA
```
authorization:key=AIzaSyAI3RrmOSoDillLnYkA5SbMDCD-ffBisdg
```
Stage
```
authorization:key=AAAAmLYbe9E:APA91bFcvqudhl7NK-pGltFQ1YgvsmTzV0lX4nWzl7DeHWPZO-O0OGyZWkvHk7W85PGocIYW7il6jNR2-o21TMJxiCukW0hFFp5lKhL-LPLCrVniZ7x2Knvw239MvgapAqmzgAq9ubZf
```
**Payload:**
```
{
  "data": {
    "default": {
      "image": "https://d3v24yjyxmlw9f.cloudfront.net/agronomy/attachments/attachments/000/009/435/layer_one_image/Irrigation.jpg?1526645324",
      "activity": "UPCOMING_CROP_SUBSTAGE",
      "additionalParameters": {
        "stageName": "Vegetative stage",
        "subStageName": "Irrigation"
      },
      "id": 7191,
      "minimumSupportedVersion": "2.0.0",
      "message": {
        "2": {
          "message": "बेहतर विकास और स्थापना के लिए नियमित अंतरालों पर फसल की सिंचाई करें",
          "heading": "प्याज"
        }
      },
      "object": "Onion"
    }
  },
  "to": "REPLACE_WITH_THE_FCM_ID_TO_WHICH_THE_NOTIFICATION_NEEDS_TO_BE_PUSHED"
}
```