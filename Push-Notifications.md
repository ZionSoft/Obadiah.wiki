To send a push notification for new translation:

````
curl -D - -X POST https://fcm.googleapis.com/fcm/send
     -H 'Content-Type:application/json'
     -H 'Authorization:key=MyServerKey'
     -d '{ "to": "/topics/newTranslation",
           "notification": {
             "title_loc_key": "text_new_translation",
             "body_loc_key": "text_new_translation_available",
             "body_loc_args": ["NewTranslationName"],
             "icon": "ic_notifica,
             "click_action":"OPEN_TRANSLATION_MANAGEMENT_ACTIVITY"
           }
         }'