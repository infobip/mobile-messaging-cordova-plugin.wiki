Inbox allows you to communicate with all active mobile users without dependency on possible poor push deliverability or users not paying attention to their push notifications.

> ### Notice
> Method for fetching the inbox uses authorization. Secure authorization is required for production applications. Read about the details of inbox authorization in the [following article](Inbox-authorization)

## Installing Inbox components

Since Cordova version [5.0.0](https://github.com/infobip/mobile-messaging-cordova-plugin/releases/tag/5.0.0) Inbox is supported by default.

## Fetching Inbox messages

Inbox messages can be fetched _only_ by personalized users (learn more about personalization [here](https://github.com/infobip/mobile-messaging-cordova-plugin/wiki/Users-and-installations#personalization-external-user-id-emails-and-phone-numbers)). It is important to mention that only personalization by External User Id is supported, however, since this Id can be any meaningful string, you can specify a unique users Phone number or Email as an External User Id but keep in mind that this is case-sensitive data.

Mobile Messaging Inbox SDK provides API for fetching messages.

This API requires a securely signed JWT (JSON Web Token encoded in Base64 format) in order to pass authentication on Infobip's server side ([See how to generate JWT](Inbox-authorization)). In order to enable this API, generate JSON Web Token (JWT) for inbox at App Profile configuration page by navigating to "JWT private keys for mobile app inbox" and press "Generate key".

```javascript
    MobileMessaging.fetchInboxMessages(
        "<# token - your JWT in Base64 #>", 
        "<# externalUserId - some user Id #>", 
        null, // for more details about this field visit Filtering options section below
        function(data) {}, //success callback
        function(err) {});  //error callback
```

For Sandbox App Profiles we also provide API that does not require user to be authenticated (uses application code based authorization):

```javascript
    MobileMessaging.fetchInboxMessagesWithoutToken(
        "<# externalUserId - some user Id #>", 
        null, // filterOptions
        function(data) {}, //success callback
        function(err) {}); //error callback
```

This API has no additional authorization and is simple to use, but can be used only for testing and demo purposes. In order to enable this API for your App Profile choose the "Application code" radio button in "Inbox authorization type" section on your [App Profile's configuration page](https://portal.infobip.com/apps/mam/profiles).

### Structure of response data

As a return for a call to `fetchInboxMessages` or `fetchInboxMessagesWithoutToken` you will get a JSON object with the following structure:
```json
    {
      "messages": "<# list of messages #>",
      "countTotal":1,
      "countUnread":0,
      "countTotalFiltered":1,
      "countUnreadFiltered":0,
      "nextCursor":"<# opaque cursor for the next page, absent when no further page is available #>"
  }
```

In addition to the list of messages, the API response includes the following fields:
`countTotal`, `countUnread`, `countTotalFiltered`, `countUnreadFiltered` and `nextCursor`. Since plugin version 8.8.0, `nextCursor` is a cursor for fetching the next page, absent when no further page is available, see [Pagination](#pagination).

You can access fields in response as:
```javascript
    MobileMessaging.fetchInboxMessages(
        "<# token - your JWT in Base64 #>",
        "<# externalUserId - some user Id #>",
        null, // filterOptions
        function(data) {
            console.log(data.countTotal);
            console.log(data.countUnread);
            console.log(data.countTotalFiltered);
            console.log(data.countUnreadFiltered);
            console.log(data.nextCursor); //undefined when no further page is available
            console.log(data.messages); //list of messages
        },
        function(err) {});  //error callback
```


### Possible error responses

You need to be very cautious about the Infobip server response when fetching users messages using JWT token based authorization. 

The error callback receives an error object with `code` and `description` fields, the same as other plugin APIs. `code` is a string, such as `"UNAUTHORIZED"`, `"ACCESS_TOKEN_MISSING"`, `"INVALID_CURSOR"` or `"20013"`. The most common Inbox error codes are listed in [Server errors](Server-errors#inbox-apis).

#### "UNAUTHORIZED"

There are many reasons why you might get "UNAUTHORIZED" error response from the Infobip backend. For security reasons, we don't disclose any details about the error, so you need to be even more cautious. One of the most common reasons for that error are:
- Expiration of the JWT token. You always have to use "fresh" token and reissue the new one in case of expiration happened or is about to happen.
- Invalid JWT token payload (missing mandatory claims or headers, typos).
- Wrong Application Code that is used to generate the JWT token. It's easy to make mistake when you have multiple App Profiles.
- Invalid secret key used for signing (a typo occurred or the key could have been revoked by you/your colleagues on [App Profile page](https://portal.infobip.com/apps/mam/profiles)).

The complete information about the JWT token requirements and implementation details can be found [here](https://github.com/infobip/mobile-messaging-cordova-plugin/wiki/Inbox-authorization).

The following example demonstrates, how you can recognize and handle the "UNAUTHORIZED" error:

```javascript
    MobileMessaging.fetchInboxMessages(
        "<# token - your JWT in Base64 #>",
        "<# externalUserId - some user Id #>",
        null, // filterOptions
        function(data) {}, function(err) {
          if (err.code === "UNAUTHORIZED") {
            //TODO: I'm pretty sure the JWT token payload is correct here,
            // it's just the token got expired,
            // I will call my backend to reissue the fresh token for me and try again.
          }
        });
```

#### "ACCESS_TOKEN_MISSING"

Another error response that you might face is "ACCESS_TOKEN_MISSING". This error means that in your [App Profile page](https://portal.infobip.com/apps/mam/profiles) it has been set up to use "JSON Web Token (JWT)" for Inbox authorization, thus in your mobile app, you need to switch to the JWT token based Inbox API:
use `MobileMessaging.fetchInboxMessages(token:externalUserId:filters:callback:errorCallback:)` instead of `MobileMessaging.fetchInboxMessagesWithoutToken(externalUserId:filters:callback:errorCallback:)`.

The complete information about the JWT token requirements and implementation details can be found [here](https://github.com/infobip/mobile-messaging-cordova-plugin/wiki/Inbox-authorization).

### Filtering options

You can specify the following filtering options to fetch Inbox messages. Expected date format is `yyyy-MM-dd'T'HH:mm:ssZZZZZ`:
- filtering by particular time interval to get messages with `sendDateTime` greater than or equal `MobileInboxFilterOptions.fromDateTime` and less than `MobileInboxFilterOptions.toDateTime`. By default or in case of `null`, filter by date/time is not applied. For example the following `fetchInboxMessages` call would return Inbox messages sent for one day:
 
```javascript
    const filterOptions = {
        fromDateTime: "2024-03-11T12:00:00+01:00",
        toDateTime: "2024-03-20T12:00:00+01:00",
        topic: null,
        topics: null,
        limit: null
    };
    
    MobileMessaging.fetchInboxMessages(
        "<# token - your JWT in Base64 #>",
        "<# externalUserId - some user Id #>",
        filterOptions,
        function(data) {}, //success callback
        function(err) {});  //error callback
```

- filtering by a specific topic can be handy if you have a specific UI/UX approach to separate messages by different topics. By default or in case of `null`, filter by topic is not applied. If both `topic` and `topics` are provided, `topic` is used and `topics` is ignored.

```javascript
    const filterOptions = {
      fromDateTime: null,
      toDateTime: null,
      topic: "myPromoTopic",
      topics: null,  // ignored when 'topic' is provided
      limit: null
    };

    MobileMessaging.fetchInboxMessages(
       "<# token - your JWT in Base64 #>",
       "<# externalUserId - some user Id #>",
       filterOptions,
       function(data) {}, //success callback
       function(err) {});  //error callback
```

- filtering by a list of topics can be handy if you have a specific UI/UX approach to show messages from multiple topics on the same place. By default, or in case of `null`, filter by topics is not applied. `topics` is used only when `topic` is not provided.

```javascript
    const filterOptions = {
      fromDateTime: null,
      toDateTime: null,
      topic: null,  // 'topics' is ignored when 'topic' is provided
      topics: ["myPromoTopic", "myOffersTopic"],
      limit: null
    };

    MobileMessaging.fetchInboxMessages(
       "<# token - your JWT in Base64 #>",
       "<# externalUserId - some user Id #>",
       filterOptions,
       function(data) {}, //success callback
       function(err) {});  //error callback
```

> Important: When filtering by the singular `topic` option without specifying a limit, the default limit is 20 messages.
> When filtering by a nonempty `topics` list, even one with a single topic, the 1000 most recent messages are fetched and then filtered by topics on the device. Messages beyond those 1000 are not returned and can't be reached with pagination.
> When a limit is specified with a `topics` list, it applies to the total number of messages returned, not per topic.

- limiting the maximum number of messages that will be returned by the Infobip server. By default, or in case of `null`, server returns 20 messages as maximum (applies to no topic filtering and to the singular `topic` option, see the note above for `topics`). Together with `cursor` it is used to fetch the inbox page by page, see [Pagination](#pagination).

- `cursor` - the `nextCursor` value returned by the previous fetch, used to fetch the next page. By default, or in case of `null`, the first page is fetched.

### Pagination

Since plugin version 8.8.0, Inbox messages can be fetched page by page using cursor pagination. Each response contains `nextCursor` when a further page is available. To fetch the next page, pass it as `cursor` in the filter options, keeping `fromDateTime`, `toDateTime` and `topic` unchanged. `limit` may change between pages. When `nextCursor` is absent, no further page is available from this request: either this is the last page, or pagination isn't available (filtering by a nonempty `topics` list, a `limit` of 0, or an older backend without cursor support, which returns only the first page). Treat the cursor as an opaque string: don't parse or construct it. A malformed cursor, or one reused with a different `topic`, `fromDateTime` or `toDateTime`, fails with error code `"INVALID_CURSOR"`; in that case fetch the first page again without a `cursor`. The cursor marks a position in the current Inbox, it is not a frozen snapshot: messages received or deleted between page fetches may make pages overlap or shift, so de-duplicate messages by `messageId` when appending pages.

The following listing shows how to fetch the whole inbox by chunks of 10 messages, from the most recent to the oldest:

```javascript
    const inboxMessages = [];
    const fetchedIds = new Set();
    const filterOptions = {
      fromDateTime: null,
      toDateTime: null,
      topic: null,
      topics: null,
      limit: 10,
      cursor: null // first page
    };

    function fetchPage(cursor) {
      MobileMessaging.fetchInboxMessages(
        "<# token - your JWT in Base64 #>",
        "<# externalUserId - some user Id #>",
        Object.assign({}, filterOptions, { cursor: cursor }),
        function(data) {
          // pages may overlap if the Inbox changes between fetches
          inboxMessages.push(...data.messages.filter(message => !fetchedIds.has(message.messageId)));
          data.messages.forEach(message => fetchedIds.add(message.messageId));
          if (data.nextCursor) {
            fetchPage(data.nextCursor); // or store it and fetch the next page when user scrolls to the end of the list
          }
        },
        function(err) {
          if (err.code === "INVALID_CURSOR") {
            // the cursor is no longer valid, start again from the first page
            inboxMessages.length = 0;
            fetchedIds.clear();
            fetchPage(null);
          }
        });
    }

    fetchPage(null);
```

> Important: Cursor pagination is not supported with `topics` filtering, because messages filtered by any nonempty `topics` list, even one with a single topic, are filtered on the device. Such responses never contain `nextCursor`, and passing a nonblank `cursor` together with a nonempty `topics` list fails with error code `"20013"` (see [Server errors](Server-errors#inbox-apis)). Use the singular `topic` option to paginate messages of one topic.

> Existing integrations that do not pass `cursor` keep working unchanged and receive the first page of messages.

## Marking Inbox messages as seen/read

You can mark Inbox messages as seen/read using the following API:
```javascript
    const messageIds = ['messageId_1', 'messageId_2', 'messageId_3']; //list of message Ids that you consider as seen by the end user
    
    MobileMessaging.setInboxMessagesSeen(
       "<# externalUserId - some user Id #>",
       messageIds,
       function(data) {}, //success callback
       function(err) {});  //error callback

```

## Deleting Inbox messages

Since plugin version 8.8.0, you can delete one or more Inbox messages using the following API. It uses the same JWT authorization as `fetchInboxMessages`:
```javascript
    const messageIds = ['messageId_1', 'messageId_2']; //list of message Ids to delete, pass a single-element list to delete one message

    MobileMessaging.deleteInboxMessages(
       "<# token - your JWT in Base64 #>",
       "<# externalUserId - some user Id #>",
       messageIds,
       function(deletedMessageIds) {}, //success callback, called with the message Ids passed for deletion
       function(err) {});  //error callback
```

For Sandbox App Profiles that use Application code based authorization, use:
```javascript
    MobileMessaging.deleteInboxMessagesWithoutToken(
       "<# externalUserId - some user Id #>",
       messageIds,
       function(deletedMessageIds) {}, //success callback
       function(err) {});  //error callback
```

Message Ids are the `messageId` values of messages returned by `fetchInboxMessages` or `fetchInboxMessagesWithoutToken`.

A single call accepts at most 100 supplied message Ids, duplicates included. Larger requests are rejected by the server with `err.code === "BAD_REQUEST"` and nothing is deleted. The plugin doesn't split them for you, so split larger selections into batches of 100, for example when deleting all loaded messages after fetching several pages:
```javascript
    const MAX_DELETE_MESSAGE_IDS = 100;
    for (let i = 0; i < messageIds.length; i += MAX_DELETE_MESSAGE_IDS) {
        const batch = messageIds.slice(i, i + MAX_DELETE_MESSAGE_IDS);
        MobileMessaging.deleteInboxMessages(token, externalUserId, batch, onBatchDeleted, onBatchError);
    }
```

### Success and error semantics

- Deletion is idempotent: messages that are missing, already deleted or don't belong to the user are treated as successfully deleted, so a failed call can safely be retried with the same message Ids.
- Success means the server accepted the deletion. A fetch made right after may still briefly return the deleted messages and previous counters until the deletion becomes visible everywhere, so remove deleted messages from your UI in the success callback instead of refetching immediately. Pages fetched shortly afterwards, including next pages of the same list, may also still contain them, so keep the deleted message Ids for a while and filter them out of fetched messages. Counters are updated by the server: you can adjust them locally for immediate feedback, but treat the counters of a later fetch as authoritative and replace local adjustments with them.
- The error callback receives the same error object as for [fetching](#possible-error-responses), with string `code` and `description` fields. Invalid arguments - blank token, blank `externalUserId`, empty `messageIds` list or blank message Id - are rejected without sending a request, with `err.code === "20013"`. Server errors are reported with their server code, for example `err.code === "UNAUTHORIZED"` (also returned when the App Profile requires JWT but `deleteInboxMessagesWithoutToken` is used; delete never returns `ACCESS_TOKEN_MISSING`), `"FORBIDDEN"` (the JWT doesn't match the External User Id, or the credentials don't belong to the application) or `"TOO_MANY_REQUESTS"`. `TOO_MANY_REQUESTS` and 5xx server errors can be retried later with backoff, this is safe even if the messages were already deleted. See [Server errors](Server-errors#inbox-apis) for the most common Inbox error codes.
- Deletion requires the device to be registered. Calls made before the registration completes fail with `err.code === "20006"` (see [Server errors](Server-errors#inbox-apis)); retry after the [registrationUpdated](Library-events) event.
