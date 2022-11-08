## Installation
#### Supported Platforms
* Android
* iOS

```
ionic cordova plugin add add com-infobip-plugins-mobilemessaging --save
npm install @ionic-native/mobilemessaging --save
```

## Usage
Add MobileMessaging to providers:

**app.module.ts:**
```typescript
import { MobileMessaging } from '@ionic-native/mobile-messaging/ngx';

...

@NgModule({
  ...

  providers: [
    ...
    MobileMessaging
    ...
  ]
  ...
})
export class AppModule { }
```

Receiving messages sample:
```typescript
import {Message, MobileMessaging, UserData} from '@ionic-native/mobile-messaging/ngx';

...

  this.mobileMessaging.init({
    applicationCode: '<your_application_code>',
    geofencingEnabled: '<true/false>',
    defaultMessageStorage: '<true/false>',
    ios: {
      notificationTypes: ['alert', 'badge', 'sound']
    },
    android: {
      notificationIcon: <String; a resource name for a status bar icon (without extension), located in '/platforms/android/app/src/main/res/mipmap'>,
      multipleNotifications: <Boolean; set to 'true' to enable multiple notifications>,
        notificationAccentColor: <String; set to hex color value in format '#RRGGBB' or '#AARRGGBB'>
   }}, (err) => {
     ...
   });
 
   this.mobileMessaging.register('messageReceived').subscribe((message: Message) => {
     ...
   });
```

## Methods definitions
```typescript

   * Starts a new Mobile Messaging session.
   *
   * @param config. Configuration for Mobile Messaging
   * @param {Function} onInitError. Error callback
   */
  init(
    config: Configuration,
    onInitError?: (error: MobileMessagingError) => void
  ) 

  /**
   * Register to event coming from MobileMessaging library.
   *
   * @param event
   */
  register(event: Event): Observable<Message>

  on(event: Event): Observable<Message>

  /**
   * Un register from MobileMessaging library event.
   *
   * @param {String} eventName
   * @param {Function} handler will be unregistered from event
   */
  unregister(event: Event): Observable<Message>

  off(event: Event): Observable<Message>

  /**
   * Saves user data to the server.
   *
   * @param {Object} userData. An object containing user data
   */
  saveUser(userData: UserData): Promise<any>

  /**
   * Fetch user data from the server.
   */
  fetchUser(): Promise<UserData>

  /**
   * Gets user data from the locally stored cache.
   */
  getUser(): Promise<UserData>

  /**
   * Saves installation to the server.
   *
   * @param {Object} installation. An object containing installation data
   */
  saveInstallation(installation: Installation): Promise<Installation>

  /**
   * Fetches installation from the server.
   */
  fetchInstallation(): Promise<Installation>

  /**
   * Gets locally cached installation.
   */
  getInstallation(): Promise<Installation>

  /**
   * Sets any installation as primary for this user.
   *
   * @param {String} pushRegistrationId of an installation
   * @param {Boolean} primary or not
   */
  setInstallationAsPrimary(
    pushRegistrationId: string,
    primary: boolean
  ): Promise<any>

  /**
   * Performs personalization of the current installation on the platform.
   *
   * @param {Object} context. An object containing user identity information as well as additional user attributes.
   */
  personalize(context: PersonalizeContext): Promise<PersonalizeContext>

  /**
   * Performs depersonalization of the current installation on the platform.
   */
  depersonalize(): Promise<any>

  /**
   * Performs depersonalization of the installation referenced by pushRegistrationId.
   *
   * @param {String} pushRegistrationId of the remote installation to depersonalize
   */
  depersonalizeInstallation(pushRegistrationId: string): Promise<any>

  /**
   * Mark messages as seen
   *
   * @param {Array} messageIds of identifiers of message to mark as seen
   */
  markMessagesSeen(messageIds: string[]): Promise<any>

  /**
   * Displays built-in error dialog so that user can resolve errors during sdk initialization.
   *
   * @param {Number} errorCode to display dialog for
   */
  showDialogForError(errorCode: number): Promise<any>

  defaultMessageStorage(): DefaultMessageStorage | undefined

```

## Types definitions
```typescript

OS = 'Android' | 'iOS';
Gender = 'Male' | 'Female';
type Event =
  | 'messageReceived'
  | 'notificationTapped'
  | 'tokenReceived'
  | 'registrationUpdated'
  | 'geofenceEntered'
  | 'actionTapped'
  | 'installationUpdated'
  | 'userUpdated'
  | 'personalized'
  | 'depersonalized';

```

### Configuration
```typescript
interface Configuration {
  /**
   * The application code of your Application from Push Portal website
   */
  applicationCode: string;
  geofencingEnabled?: boolean;
  /**
   * Message storage save callback
   */
  messageStorage?: string;
  defaultMessageStorage?: boolean;
  ios?: {
    notificationTypes?: string[];
    forceCleanup?: boolean;
    logging?: boolean;
  };
  android?: {
    notificationIcon: string; // a resource name for a status bar icon (without extension), located in '/platforms/android/app/src/main/res/mipmap'
    multipleNotifications: boolean;
    notificationAccentColor: string;
  };
  privacySettings?: {
    applicationCodePersistingDisabled?: boolean;
    userDataPersistingDisabled?: boolean;
    carrierInfoSendingDisabled?: boolean;
    systemInfoSendingDisabled?: boolean;
  };
  notificationCategories?: [
    {
      identifier?: string;
      actions?: [
        {
          identifier?: string;
          title?: string;
          foreground?: boolean;
          authenticationRequired?: boolean;
          moRequired?: boolean;
          destructive?: boolean;
          icon?: string;
          textInputActionButtonTitle?: string;
          textInputPlaceholder?: string;
        }
      ];
    }
  ];
}

```

### UserData
```typescript
interface UserData {
  externalUserId: string;
  firstName?: string;
  lastName?: string;
  middleName?: string;
  gender?: Gender;
  birthday?: Date;
  phones?: string[];
  emails?: string[];
  tags?: string[];
  customAttributes?: Record<string, string>;
}
```

### Installation
```typescript
interface Installation {
  isPrimaryDevice?: boolean;
  isPushRegistrationEnabled?: boolean;
  notificationsEnabled?: boolean;
  geoEnabled?: boolean;
  sdkVersion?: string;
  appVersion?: string;
  os?: OS;
  osVersion: string;
  deviceManufacturer?: string;
  deviceModel?: string;
  deviceSecure?: boolean;
  language?: string;
  deviceTimezoneId?: string;
  applicationUserId?: string;
  deviceName?: string;
  customAttributes?: Record<string, string>;
}
```

### UserIdentity
```typescript
interface UserIdentity {
  phones?: string[];
  emails?: string[];
  externalUserId: string;
}
```

### PersonalizeContext
```typescript
interface PersonalizeContext {
  userIdentity: UserIdentity;
  userAttributes?: Record<string, string>;
  forceDepersonalize?: boolean;
}
```

### Message
```typescript
interface Message {
  messageId: string;
  title?: string;
  body?: string;
  sound?: string;
  silent?: boolean;
  customPayload?: Record<string, string>;
  internalData?: string;
  receivedTimestamp?: number;
  seenDate?: number;
  contentUrl?: string;
  seen?: boolean;
  geo?: boolean;
  originalPayload?: Record<string, string>; // iOS only
  vibrate?: boolean; // Android only
  icon?: string; // Android only
  category?: string; // Android only
}
```

### MobileMessagingError
```typescript
interface MobileMessagingError {
  code: string;
  message: string;
}
```

### DefaultMessageStorage
```typescript
class DefaultMessageStorage {
  find(messageId: string, callback: (message: Message) => void)

  findAll(callback: (messages: Message[]) => void)

  delete(messageId: string, callback: () => void)

  deleteAll(callback: () => void)
}

```
