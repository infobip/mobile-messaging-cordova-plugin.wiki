SDK provides a method which you can call to display a system dialog which will help users resolve such issues. You will need to handle an error code provided by the library when initialization fails.
```javascript
MobileMessaging.init(
    { ... },
    function (error) {
        console.log('Init error: ' + error.description);
        if (error.code) {
            displayErrorDialog(error.code);
        }
    }
);

function displayErrorDialog(errorCode) {
    MobileMessaging.showDialogForError(errorCode, function () {
          console.log('The issue was resolved by user');
          // re-init SDK
      }, function (error) {
          console.log('User failed to resolve the issue: " + error.description);
      });
};
...
```

<details><summary>expand to see Ionic code</summary>
<p>

```typescript
MobileMessaging.init(
    { ... },
    function (error) {
        console.log('Init error: ' + error.description);
        if (error.code) {
            displayErrorDialog(error.code);
        }
    }
);

function displayErrorDialog(errorCode) {
    MobileMessaging.showDialogForError(errorCode).then(function () {
        console.log("The issue was resolved by user");

        // re-init SDK
    }, function(error) {
        console.log("User failed to resolve the issue: " + error.description);
    });
};
...
```

</p>
</details>