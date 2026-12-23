---
title: Cordova App Inbox
excerpt: 'Learn how to add the CleverTap App Inbox to your Cordova app. '
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
# Overview

The CleverTap Cordova SDK allows you to show App Inbox messages to your users. You can use the built-in App Inbox or build your own. Design App Inbox messages in the CleverTap Dashboard.

## Use the Built-In App Inbox

Initializing the Inbox triggers two callbacks: `onCleverTapInboxDidInitialize` and `onCleverTapInboxMessagesDidUpdate`.

```javascript JavaScript
CleverTap.initializeInbox()
```

```javascript JavaScript
document.addEventListener('onCleverTapInboxDidInitialize', () => {
            
CleverTap.showInbox({'tabs': ['Offers', 'Promotions'],
        'navBarTitle': 'My App Inbox',
        'navBarTitleColor': '#FF0000',
        'navBarColor': '#FFFFFF',
        'inboxBackgroundColor': '#AED6F1',
        'backButtonColor': '#00FF00',
        'unselectedTabColor': '#0000FF',
        'selectedTabColor': '#FF0000',
        'selectedTabIndicatorColor': '#000000',
        'noMessageText': 'No message(s)',
        'noMessageTextColor': '#FF0000'})   
        }
    )
```

When a new inbox message arrives, the SDK calls the `inboxMessagesDidUpdate()` callback.

```javascript JavaScript
document.addEventListener('onCleverTapInboxMessagesDidUpdate', () => {
            log("Inbox updated")
        }
    )
```

### Create Your Own App Inbox

To build your own App Inbox, call the following APIs:

#### Initialize App Inbox

Initialize App Inbox before you call any other inbox method.

```javascript JavaScript
CleverTap.initializeInbox()
```

#### Show App Inbox

Show the built-in inbox and customize its colors and text with the following options.

```javascript JavaScript
CleverTap.showInbox({'tabs': ['Offers', 'Promotions'],
        'navBarTitle': 'My App Inbox',
        'navBarTitleColor': '#FF0000',
        'navBarColor': '#FFFFFF',
        'inboxBackgroundColor': '#AED6F1',
        'backButtonColor': '#00FF00',
        'unselectedTabColor': '#0000FF',
        'selectedTabColor': '#FF0000',
        'selectedTabIndicatorColor': '#000000',
        'noMessageText': 'No message(s)',
        'noMessageTextColor': '#FF0000'})   
        }
    )
```

#### Get Total Inbox Message Count

Get the total number of inbox messages.

```javascript JavaScript
CleverTap.getInboxMessageCount(val => log("Inbox read message count" + val))
```

#### Get Total Inbox Unread Count

Get the number of unread inbox messages.

```javascript JavaScript
CleverTap.getInboxMessageUnreadCount(val => log("Inbox unread message count" + val))
```

#### Get All Inbox Messages

Get all inbox messages.

```javascript JavaScript
CleverTap.getAllInboxMessages(val => log("Inbox messages are " + val))
```

#### Get All Inbox Unread Messages

Get only the unread inbox messages.

```javascript JavaScript
CleverTap.getUnreadInboxMessages(val => log("Unread Inbox messages are " + val))
```

#### Get an Inbox Message by ID

Get one inbox message by its message ID.

```javascript JavaScript
CleverTap.getInboxMessageForId("1642753141_1642755745", val => log("Inbox message is " + JSON.stringify(val)))
```

#### Delete an Inbox Message by ID

Delete one inbox message by its message ID.

```javascript JavaScript
CleverTap.deleteInboxMessageForId("messageId")
```

#### Mark an Inbox Message as Read by ID

Mark one inbox message as read by its message ID.

```javascript JavaScript
CleverTap.markReadInboxMessageForId("messageId")
```

#### Raise the Notification Viewed Event

Raise the Notification Viewed event for an inbox message. The message ID must be a string.

```javascript JavaScript
CleverTap.pushInboxNotificationViewedEventForId("messageId")
```

#### Raise the Notification Clicked Event

Raise the Notification Clicked event for an inbox message. The message ID must be a string.

```javascript JavaScript
CleverTap.pushInboxNotificationClickedEventForId("messageId")
```

## Cross-Device Sync

<Callout icon="📘" theme="info">
  ### SDK Compatibility

  To use the CleverTap Cross-Device Sync feature, you must integrate the CleverTap Cordova SDK version 5.1.0 or above.
</Callout>

When Cross-Device Sync is enabled on your CleverTap account, CleverTap keeps inbox state consistent across all of a user's devices automatically:

* Messages marked as read on one device appear as read on all other devices at the next fetch.
* CleverTap removes messages deleted on one device from all other devices at the next fetch.
* The SDK raises the `Notification Viewed` event only once per message. If the user already read a message on another device, the SDK suppresses the Viewed event to avoid duplicate analytics.
* The SDK fetches automatically on app launch and user login. Use `fetchInbox()` or pull-to-refresh to trigger an immediate sync.

No more developer setup is required. Sync starts automatically once your account is enabled for App Inbox Cross-Device Sync. It works with both the built-in and custom inbox.

## Pull-to-Refresh Gesture

<Callout icon="📘" theme="info">
  ### SDK Compatibility

  To use the Pull-to-Refresh Gesture in the built-in inbox, you must integrate the CleverTap Cordova SDK version 5.1.0 or above.
</Callout>

The built-in inbox (`showInbox()`) includes a pull-to-refresh gesture. Users swipe down to trigger a fresh fetch from the server. No more developer code is required.

For accounts not enabled for App Inbox Cross-Device Sync, the SDK disables the pull-to-refresh gesture. The message list stays visible and scrollable. Only the swipe gesture is hidden.

<Callout icon="📘" theme="info">
  ### Throttle Window

  Pull-to-refresh calls `fetchInbox()`, so both share one 5-minute throttle window. The window prevents repeated refresh requests, and the SDK silently drops calls within it.
</Callout>

## On-Demand Inbox Fetch

<Callout icon="📘" theme="info">
  ### SDK Compatibility

  To use the On-Demand Inbox Fetch feature, you must integrate the CleverTap Cordova SDK version 5.1.0 or above.
</Callout>

The SDK fetches the inbox automatically on app launch and user login. Use `fetchInbox()` to refresh on demand, for example, to power a custom refresh button in your own inbox user interface. The callback is optional.

```javascript JavaScript
// Fire-and-forget
CleverTap.fetchInbox();

// With result callback
CleverTap.fetchInbox((success) => {
    console.log("Inbox fetch result: " + success);
});
```

The callback receives a boolean:

* `true`: the SDK fetched the messages and applied them to the local cache.
* `false`: the fetch did not complete. For example, the call was throttled, the account is not enabled for Cross-Device Sync, or a network failure occurred.

<Callout icon="📘" theme="info">
  ### Throttle Window

  Pull-to-refresh calls `fetchInbox()`, so both share one 5-minute throttle window. The window prevents repeated refresh requests, and the SDK silently drops calls within it. Fetches triggered automatically on app launch and user login do not count against this window.
</Callout>

## Raise Events for Tracking

If you build a custom App Inbox, raise the Notification Viewed event before you mark a message as read. The SDK also suppresses rapid duplicate events.

<Callout icon="⚠️" theme="warn">
  ### Event Order

  * On accounts enabled for App Inbox Cross-Device Sync, call `pushInboxNotificationViewedEventForId(messageId)` before `markReadInboxMessageForId(messageId)`. If you call them in the reverse order, the SDK silently drops the _Notification Viewed_ event. The SDK suppresses that event for messages already marked as read.
  * The SDK automatically suppresses rapid duplicate _Notification Viewed_ and _Notification Clicked_ events raised for the same inbox message.
</Callout>
