Mobile Messaging SDK has an API to mark messages as seen by user. This is usually done when user opens a particular message. Message can be obtained either via `messageReceived` event or together with geo area with `geofenceEntered` event (via geo.message).

```javascript
var message = `...`;

MobileMessaging.markMessagesSeen([message.messageId], function(messageIds) {
    console.log("message ids marked as seen: " + messageIds);
}, function(error){
    console.log(error.description);
});
```

<details><summary>expand to see Ionic code</summary>
<p>

```typescript
var message = `...`;

MobileMessaging.markMessagesSeen([message.messageId]).then(function(messageIds) {
    console.log("message ids marked as seen: " + messageIds);
}, function(error){
    console.log(error.description);
});
```

</p>
</details>

Note that corresponding SDK function accepts array of message IDs as input parameter. You can also set success and error callbacks. Success callback will provide array of message IDs that were marked as seen. Error callback will notify about an error and provide description of error if any. 
