# Migration from `8.7.x` to `8.8.x`

Version 8.8.0 adds cursor-based pagination and message deletion to the [Inbox](Inbox) APIs. Existing `fetchInboxMessages` and `fetchInboxMessagesWithoutToken` calls keep working without changes.

The Inbox error format was unified across platforms, which may affect your error handling if you compare error codes.

## What changed

### Inbox error `code` is always a String

Errors from `fetchInboxMessages`, `fetchInboxMessagesWithoutToken`, `setInboxMessagesSeen`, `deleteInboxMessages` and `deleteInboxMessagesWithoutToken` now always report `code` as a String, on both Android and iOS.

| Platform | API                | Before                                                                                       | After                                       |
|----------|--------------------|----------------------------------------------------------------------------------------------|---------------------------------------------|
| iOS      | fetch, set seen    | Errors without a server code (for example network errors) reported a Number, e.g. `-1009`     | String, e.g. `"-1009"`                      |
| iOS      | fetch, set seen    | Not registered yet reported `1`                                                              | `"20006"`, same as Android                  |
| Android  | fetch, set seen    | `code` was `null`, only `description` was set                                                | The SDK's code, e.g. `"20006"` or the server's code |

Server codes such as `"UNAUTHORIZED"` were already Strings and are not affected.

If you compare Inbox error codes against numbers, compare against strings instead:

```javascript
// Before
if (error.code === -1009) { ... }

// After
if (error.code === "-1009") { ... }
```

See [Server errors](Server-errors#inbox-apis) for the most common Inbox error codes.

### iOS fetch and set seen report an error when the Inbox isn't available

Previously, if MobileMessaging wasn't initialized, iOS `fetchInboxMessages*` and `setInboxMessagesSeen` never called back. They now call the error callback with a `description` and no `code`, same as the new delete APIs.

### Invalid argument types are rejected

Inbox APIs now reject arguments of the wrong type before calling the native SDK, with an error that has a `description` and no `code`. For example, `filterOptions` must be an object or `null`, and on Android a `null` token or External User Id is no longer sent to the server as the string `"null"`.

## Migration steps

1. Update the plugin:
   ```bash
   cordova plugin remove com-infobip-plugins-mobilemessaging
   cordova plugin add com-infobip-plugins-mobilemessaging@8.8.x
   ```
2. If your Inbox error handling compares `error.code` against numbers, compare against strings instead.
3. Optionally, use `nextCursor` for pagination and the new delete APIs, see [Inbox](Inbox).

## See also

- [Inbox](Inbox): pagination and deleting messages
- [Server errors](Server-errors#inbox-apis): Inbox error codes
