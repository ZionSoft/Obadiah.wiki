To send a push notification for a new translation:
````
curl -D - -X POST https://fcm.googleapis.com/fcm/send
     -H 'Content-Type:application/json'
     -H 'Authorization:key=MyServerKey'
     -d '{ "to": "/topics/newTranslation",
           "notification": {
             "title_loc_key": "text_new_translation",
             "body_loc_key": "text_new_translation_available",
             "body_loc_args": ["NewTranslationName"],
             "icon": "ic_notification",
             "click_action":"OPEN_TRANSLATION_MANAGEMENT_ACTIVITY"
           }
         }'
````

To send a push notification to show a verse:
````
curl -D - -X POST https://fcm.googleapis.com/fcm/send
     -H 'Content-Type:application/json'
     -H 'Authorization:key=MyServerKey'
     -d '{ "to": "/topics/verses",
           "data": {
             "type":"verse",
             "attrs":"{\"book\":bookIndex,\"chapter\":chapterIndex,\"verse\":verseIndex}"
           }
         }'
````