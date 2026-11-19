The MobileMessaging plugin provides `MobileMessagingError` representation for the server error data.
The following example demonstrates how an error code and message attributes may be retrieved from the error object:

```javascript
var userData = {
    phones: ["38516419710"],
    emails: ["john.doe@infobip.com"],
    externalUserId: "ExternalId",
};

MobileMessaging.saveUser(
    userData,
    function (user) {
        // Here you can use updated instance of the user
    },
    function (err) {
        // Error handling
        console.log('MobileMessaging: code ' + err.code);
        console.log('MobileMessaging: details ' + err.description);
    }
);
```

<details><summary>expand to see Ionic code</summary>
<p>

```typescript
var userData = {
    phones: ["38516419710"],
    emails: ["john.doe@infobip.com"],
    externalUserId: "ExternalId",
};

MobileMessaging.saveUser(userData).then(
    function (user) {
        // Here you can use updated instance of the user
    },
    function (err) {
        // Error handling
        console.log('MobileMessaging: code ' + err.code);
        console.log('MobileMessaging: details ' + err.description);
    }
);
```

</p>
</details>

### User/Installation data APIs

| Error code                       | Error message                                                     | Explanations                                                                                                                                                                                                                                                                                                                                                                                          |
|----------------------------------|-------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| EMAIL_INVALID                    | "Invalid email: {email}"                                          | Emails should have valid format (https://tools.ietf.org/html/rfc2822)                                                                                                                                                                                                                                                                                                                                 |
| PHONE_INVALID                    | Invalid phone number: {number} ({details})                        | Phone number should have valid format (https://en.wikipedia.org/wiki/E.164)                                                                                                                                                                                                                                                                                                                           |
| USER_IDENTITY_INVALID            | UserIdentity does not have any identity field set                 | UserIdentity must have at least one field (phone/email/externalUserId) set, the SDK takes care of it by providing failable initializer for you                                                                                                                                                                                                                                                        |
| USER_MERGE_INTERRUPTED           | User update violates unique key constraint                        | This error may happen when you try to `saveUser` with a unique attribute that refers to another Person record on the server                                                                                                                                                                                                                                                                           |
| PERSONALIZATION_IMPOSSIBLE       | Installation is not depersonalized. Personalization is prohibited | This error happens when you try to re-personalize current installation using UserIdentity that currently identifies another person. In such cases, you need to depersonalize first. To make both operations (depersonalize and personalize again) at once, use `MobileMessaging.personalize(forceDepersonalize: true, ...)` API                                                                       |
| AMBIGUOUS_PERSONALIZE_CANDIDATES | Several users satisfy supplied user identity                      | This error happens when you try to personalize current installation with a UserIdentity matching several existing persons. This operation cannot be done by design. We recommend either to use only one field for personalization as a best practice, or to pay very close attention to what you personalize your installations with - keep it consistent and unique                                  |
| USER_DATA_RESTRICTED             | User update access is restricted                                  | This error happens when you use `saveUser', but you have set up "Restrict saving sensitive data from SDK" for the application profile in your Infobip account.                                                                                                                                                                                                                                        |
| REQUEST_FORMAT_INVALID           | {Field name} should be {supported type}                           | Predefined user/installation data attribute has the wrong type. The SDK takes care of types for predefined user/installation attributes for you                                                                                                                                                                                                                                                       |
| APP_CODE_MISSING                 | Application code not provided                                     | Application code is a mandatory parameter for all server requests                                                                                                                                                                                                                                                                                                                                     |
| NO_REGISTRATION                  | Registration does not exist                                       | In most cases the error means that the current push registration was expired and is no longer valid. We detect when the FCM token becomes invalid and we expire the push registration accordingly                                                                                                                                                                                                     |
| PERSON_DELETED                   | Person for provided registration was deleted                      | This error occurs when an installation is personalized with a person profile, and that particular person profile is deleted either via an API ([single](https://www.infobip.com/docs/api/customer-engagement/people/delete-a-person) or [batch](https://www.infobip.com/docs/api/customer-engagement/people/batch-people-delete)), or through the `Customer Profiles -> Persons (formerly People -> Persons)` section in your Infobip account |
| JWT_TOKEN_STRUCTURE_INVALID      | JWT token structure invalid                                       | This error is returned when token verification failed, check error's message for details. The JWT has a defined structure it should follow, it is described in [JSON Web Token (JWT) structure and generation example](JSON-Web-Token-(JWT)-structure-and-generation-example)                                                                                                                         |
| JWT_TOKEN_EXPIRED                | JWT token is expired                                              | This error is returned when token's expiration claim is in the past                                                                                                                                                                                                                                                                                                                                   |

### Other APIs (seen, messages sync, message sending)

| Error code                 | Error message                  | Explanations                                                                                                                                                                            |
|----------------------------|--------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0                          | Something went wrong [10000]   | This is really unknown, and most likely we are already working to fix things                                                                                                            |
| 1                          | Invalid Application Id [10001] | The application code you've provided to the SDK doesn't exist                                                                                                                           |
| 2, 4, 7, 8, 10, 11, 12, 13 | Internal service error [xxxxx] | There is nothing you can do with these errors, except retrying later. Most likely we're already fixing stuff, but you are always welcome to ask for support at push.support@infobip.com |

### Inbox APIs

The Inbox APIs (`fetchInboxMessages`, `fetchInboxMessagesWithoutToken`, `deleteInboxMessages`, `deleteInboxMessagesWithoutToken`, `setInboxMessagesSeen`) report errors through the same error object, with `code` and `description` fields. `code` is always a string, compare it against the values below (the most common ones), for example `err.code === "UNAUTHORIZED"` or `err.code === "20013"`. Errors raised by the plugin itself before calling the native SDK, for example when an argument has a wrong type or MobileMessaging isn't initialized, have no `code`; check `description` for details.

| Error code           | Explanations                                                                                                                                                                                                                                                                                                                                     |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 20013                | Invalid Inbox parameters, rejected locally without sending a request. It is returned for a blank token or External User Id, an empty `messageIds` list or a blank message Id when deleting, and for a nonblank `cursor` combined with a nonempty `topics` list when fetching. Check `description` for details and correct the input. A blank token never falls back to Application code authorization |
| 20006                | The installation isn't registered yet, rejected locally without sending a request. Reported with this code on both Android and iOS. Retry after the [registrationUpdated](Library-events) event. Not to be confused with the server's `NO_REGISTRATION`                                                                                         |
| INVALID_CURSOR       | Fetch only. The `cursor` is malformed, or was reused with a different `topic`, `fromDateTime` or `toDateTime` than the fetch that returned it. Reset pagination and fetch the first page without a `cursor`                                                                                                                                      |
| UNAUTHORIZED         | The authorization data is invalid: wrong or deleted Application code, or the JWT is missing, expired, has an invalid payload or was signed with a wrong or revoked key. See [Inbox authorization](Inbox-authorization). For delete, it is also returned when `deleteInboxMessagesWithoutToken` is used with an App Profile that requires JWT    |
| ACCESS_TOKEN_MISSING | Fetch only. The App Profile uses "JSON Web Token (JWT)" Inbox authorization, so `fetchInboxMessagesWithoutToken` can't be used. Use `fetchInboxMessages` with a JWT instead. Delete reports the same situation as `UNAUTHORIZED`                                                                                                               |
| BAD_REQUEST          | Delete. More than 100 message Ids (duplicates included) were passed in a single call, nothing is deleted. Split them into batches of 100                                                                                                                                                                                                                       |
| FORBIDDEN            | Delete. The JWT doesn't match the External User Id, or the credentials don't belong to the application                                                                                                                                                                                                                                         |
| TOO_MANY_REQUESTS    | Delete. The rate limit was exceeded. Retry later with backoff; retrying a delete is safe even if the messages were already deleted. The same applies to 5xx server errors                                                                                                                                                                      |

> Plugin versions based on old native Android SDKs (Android before 13.22.x, Huawei before 7.11.x) used `20013` for JWT structure errors. These are now reported as `JWT_TOKEN_STRUCTURE_INVALID` (see [User/Installation data APIs](#userinstallation-data-apis)), and for the Inbox APIs `20013` means invalid Inbox parameters.
