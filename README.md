# @capgo/capacitor-recaptcha

Protect sign-ups, logins and payments in your Capacitor app with reCAPTCHA tokens on web, Android and iOS, verified by your backend.

<a href="https://capgo.app/?ref=plugin_recaptcha"><img src="https://capgo.app/readme-banner.svg?repo=Cap-go/capacitor-recaptcha" alt="Capgo - Build Capacitor apps with AI, ship updates instantly" /></a>

<div align="center">
  <p><b>Capgo</b>: push fixes to your Capacitor users in minutes, build signed iOS and Android apps without a Mac, and roll back in one click.</p>
  <h2><a href="https://capgo.app/register/?ref=plugin_recaptcha">➡️ Get started for free</a></h2>
  <p>14-day unlimited free trial. No credit card required</p>
</div>

> 🤖 **Building with an AI coding agent?** Install [Capgo skills](https://capgo.app/skills/?ref=plugin_recaptcha) so Claude Code, Codex, Cursor, Copilot, or Gemini CLI know how to install and use `@capgo/capacitor-recaptcha` in your Capacitor app: `npx skills add Cap-go/capgo-skills`. Then ask your agent: *"Add @capgo/capacitor-recaptcha to my Capacitor app and wire it up."* [Agent setup guides](https://capgo.app/agents/?ref=plugin_recaptcha) · [Hosted MCP](https://capgo.app/docs/ai/mcp/?ref=plugin_recaptcha)

<p align="center">
  <img src="https://raw.githubusercontent.com/Cap-go/capacitor-recaptcha/main/assets/github-social-preview.png" alt="@capgo/capacitor-recaptcha for Capacitor apps" width="300" />
</p>

## Built and maintained with AI

We build, improve and fix our plugins with heavy use of AI, so issues usually get fixed in under a day and pull requests get feedback the same day. A human still reviews, tests and merges 50+ pull requests daily.

- Most plugin issues get a fix pull request the same day, often within a couple of hours, and are usually resolved in one to two days.
- Every pull request goes through our AI review system, usually within minutes.
- Our AI pre-checks tests, code review, conventions and security, then a human reviews, tests and merges.
- A human, Martin, reviews, tests and merges 50+ pull requests every day.
- In the last 90 days, 95% of plugin issues were resolved.

[Learn more about how we build with AI](https://capgo.app/docs/plugins/ai-engineering/)

## Key features

- **Load**: `load()` initializes and caches the reCAPTCHA client.
- **Execute**: `execute()` returns a token for an action, ready for backend verification.
- **Mobile**: reCAPTCHA Enterprise SDKs on Android and iOS.
- **Web**: reCAPTCHA v3 with `api.js`, or reCAPTCHA Enterprise with `enterprise.js`.
- **Per-platform keys**: `androidSiteKey`, `iosSiteKey` and `webSiteKey` win over the shared `siteKey` set at the same level.
- **Platforms**: iOS, Android and Web.

Capacitor plugin for generating reCAPTCHA tokens on Web, Android, and iOS.

It supports:

- Web reCAPTCHA v3 with `api.js`
- Web reCAPTCHA Enterprise with `enterprise.js`
- Android and iOS reCAPTCHA Enterprise/mobile SDKs

Use it before sensitive actions such as login, signup, checkout, password reset, or abuse-prone form submissions. The token must be sent to your backend and verified by creating a reCAPTCHA assessment.

## Compatibility

| Plugin version | Capacitor compatibility | Maintained |
| -------------- | ----------------------- | ---------- |
| v9.*.* | v9.*.* | Yes |
| v8.*.* | v8.*.* | On demand |
| v7.*.*         | v7.*.*                  | On demand  |
| v6.*.*         | v6.*.*                  | No         |
| v5.*.*         | v5.*.*                  | No         |

The major version of this plugin follows the major version of Capacitor.

## Migrating from v8 to v9

v9 of `@capgo/capacitor-recaptcha` targets Capacitor 9. Update Capacitor and this plugin together, then sync the native projects:

```bash
npm install @capacitor/core@^9.0.0 @capacitor/cli@^9.0.0 @capacitor/ios@^9.0.0 @capacitor/android@^9.0.0 @capgo/capacitor-recaptcha@^9.0.0
npx cap sync
```

Capacitor 9 needs Node.js 24+, iOS 16+ (Xcode 27) and Android minSdk 26 / compileSdk 37. Follow the official [Capacitor 9 update guide](https://capacitorjs.com/docs/updating/9-0) for the app side changes.

No plugin API was removed: the JavaScript API of v9 is the same as v8.

## Install

You can use our AI-Assisted Setup to install the plugin. Add the Capgo skills to your AI tool using the following command:

```bash
npx skills add https://github.com/cap-go/capacitor-skills --skill capacitor-plugins
```

Then use the following prompt:

```text
Use the `capacitor-plugins` skill from `cap-go/capacitor-skills` to install the `@capgo/capacitor-recaptcha` plugin in my project.
```

If you prefer Manual Setup, install the plugin by running the following commands and follow the platform-specific instructions below:

```bash
npm install @capgo/capacitor-recaptcha
npx cap sync
```

## Configuration

```typescript
import type { CapacitorConfig } from '@capacitor/cli';
import '@capgo/capacitor-recaptcha';

const config: CapacitorConfig = {
  appId: 'com.example.app',
  appName: 'Example',
  webDir: 'dist',
  plugins: {
    Recaptcha: {
      androidSiteKey: 'ANDROID_SITE_KEY',
      iosSiteKey: 'IOS_SITE_KEY',
      webSiteKey: 'WEB_SITE_KEY',
      enterprise: true,
    },
  },
};

export default config;
```

You can also pass `siteKey` directly to `load()` or `execute()` when the key is environment-specific.

## Usage

```typescript
import { Recaptcha } from '@capgo/capacitor-recaptcha';

await Recaptcha.load();

const { token } = await Recaptcha.execute({
  action: 'login',
});

await fetch('/api/recaptcha-assessment', {
  method: 'POST',
  headers: { 'content-type': 'application/json' },
  body: JSON.stringify({ token, action: 'login' }),
});
```

For regular Web reCAPTCHA v3:

```typescript
const { token } = await Recaptcha.execute({
  siteKey: 'WEB_V3_SITE_KEY',
  enterprise: false,
  action: 'signup',
});
```

## Platform Setup

### Android

Create an Android mobile application key in Google Cloud reCAPTCHA and use it as `androidSiteKey` or `siteKey`.

Android uses Google's mobile reCAPTCHA SDK. Regular, non-Enterprise reCAPTCHA v3 is only available on Web in this plugin; `enterprise: false` is rejected on Android.

The plugin depends on:

```gradle
com.google.android.recaptcha:recaptcha:18.8.0
```

Google's Android reCAPTCHA SDK requires core library desugaring in the consuming app. The plugin enables it automatically during `npx cap sync android` and adds:

```gradle
com.android.tools:desugar_jdk_libs:2.1.5
```

You can override the version from your app Gradle config with `recaptchaVersion`.
You can override the desugaring dependency with `desugarJdkLibsVersion`.

### iOS

Create an iOS mobile application key in Google Cloud reCAPTCHA and use it as `iosSiteKey` or `siteKey`.

iOS uses Google's `RecaptchaEnterprise` mobile SDK. Regular, non-Enterprise reCAPTCHA v3 is only available on Web in this plugin; `enterprise: false` is rejected on iOS.

The plugin ships both Swift Package Manager and CocoaPods metadata and depends on Google's `RecaptchaEnterprise` iOS SDK.

### Web

Use a website key. Set `enterprise: true` for reCAPTCHA Enterprise or `enterprise: false` for regular reCAPTCHA v3.

## Notes

- Tokens are single-use and should be generated immediately before the protected backend request.
- Validate every token on your backend by creating a reCAPTCHA assessment.
- The old Cordova `sitekeyAndroid` and `sitekeyWeb` option names are accepted as migration aliases in call options and Capacitor config.
- `sitekeyIos` and `sitekeyIOS` are accepted as iOS migration aliases in call options and Capacitor config.

## Example App

The `example-app/` folder links to the local plugin with `file:..`.

```bash
cd example-app
npm install
npm run start
```

<!-- capgo-related-plugins:start -->
## Related Capgo Plugins

### Related & complementary Capgo plugins

- [`@capgo/capacitor-app-attest`](https://github.com/Cap-go/capacitor-app-attest) ([docs](https://capgo.app/docs/plugins/app-attest/)) — Google reCAPTCHA & reCAPTCHA Enterprise anti-bot tokens. Adds user/bot risk scoring alongside hardware attestation.

<!-- capgo-related-plugins:end -->

## API

<docgen-index>

* [`load(...)`](#load)
* [`execute(...)`](#execute)
* [`getPluginVersion()`](#getpluginversion)
* [Interfaces](#interfaces)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

reCAPTCHA plugin API.

### load(...)

```typescript
load(options?: LoadOptions | undefined) => Promise<LoadResult>
```

Load and cache the reCAPTCHA client for the current platform.

`execute()` loads the client automatically when needed, so calling this method is optional.

| Param         | Type                                                |
| ------------- | --------------------------------------------------- |
| **`options`** | <code><a href="#loadoptions">LoadOptions</a></code> |

**Returns:** <code>Promise&lt;<a href="#loadresult">LoadResult</a>&gt;</code>

**Since:** 8.0.0

--------------------


### execute(...)

```typescript
execute(options: ExecuteOptions) => Promise<ExecuteResult>
```

Execute reCAPTCHA for an action and return a token for backend assessment.

| Param         | Type                                                      |
| ------------- | --------------------------------------------------------- |
| **`options`** | <code><a href="#executeoptions">ExecuteOptions</a></code> |

**Returns:** <code>Promise&lt;<a href="#executeresult">ExecuteResult</a>&gt;</code>

**Since:** 8.0.0

--------------------


### getPluginVersion()

```typescript
getPluginVersion() => Promise<PluginVersionResult>
```

Returns the platform implementation version marker.

**Returns:** <code>Promise&lt;<a href="#pluginversionresult">PluginVersionResult</a>&gt;</code>

**Since:** 8.0.0

--------------------


### Interfaces


#### LoadResult

Result returned after the client is loaded.

| Prop             | Type                                     | Description                            | Since |
| ---------------- | ---------------------------------------- | -------------------------------------- | ----- |
| **`loaded`**     | <code>boolean</code>                     | Whether the platform client is ready.  | 8.0.0 |
| **`siteKey`**    | <code>string</code>                      | Site key used to load the client.      | 8.0.0 |
| **`enterprise`** | <code>boolean</code>                     | Whether Enterprise mode was requested. | 8.0.0 |
| **`platform`**   | <code>'web' \| 'ios' \| 'android'</code> | Platform that loaded the client.       | 8.0.0 |


#### LoadOptions

Options used to load the reCAPTCHA client.

| Prop                 | Type                 | Description                                                                                                                                                                                                                                      | Default           | Since |
| -------------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------- | ----- |
| **`siteKey`**        | <code>string</code>  | Site key to use for this call. If omitted, the plugin reads the platform-specific key from Capacitor config.                                                                                                                                     |                   | 8.0.0 |
| **`androidSiteKey`** | <code>string</code>  | Android site key.                                                                                                                                                                                                                                |                   | 8.0.0 |
| **`iosSiteKey`**     | <code>string</code>  | iOS site key.                                                                                                                                                                                                                                    |                   | 8.0.0 |
| **`webSiteKey`**     | <code>string</code>  | Web site key.                                                                                                                                                                                                                                    |                   | 8.0.0 |
| **`sitekeyAndroid`** | <code>string</code>  | Legacy Cordova Android site key alias.                                                                                                                                                                                                           |                   | 8.1.1 |
| **`sitekeyIos`**     | <code>string</code>  | Legacy-style iOS site key alias.                                                                                                                                                                                                                 |                   | 8.1.1 |
| **`sitekeyIOS`**     | <code>string</code>  | Legacy-style iOS site key alias.                                                                                                                                                                                                                 |                   | 8.1.1 |
| **`sitekeyWeb`**     | <code>string</code>  | Legacy Cordova Web site key alias.                                                                                                                                                                                                               |                   | 8.1.1 |
| **`enterprise`**     | <code>boolean</code> | Web mode switch. Web uses `enterprise.js` when true and regular reCAPTCHA v3 `api.js` when false. Android and iOS use Google's mobile reCAPTCHA SDK, which is Enterprise/mobile only. Passing `enterprise: false` on Android or iOS is rejected. | <code>true</code> | 8.0.0 |
| **`language`**       | <code>string</code>  | Optional language code for the Web reCAPTCHA script.                                                                                                                                                                                             |                   | 8.0.0 |


#### ExecuteResult

Result returned after executing a protected action.

| Prop             | Type                                     | Description                                                                             | Since |
| ---------------- | ---------------------------------------- | --------------------------------------------------------------------------------------- | ----- |
| **`token`**      | <code>string</code>                      | Token generated by reCAPTCHA. Send this to your backend and create an assessment there. | 8.0.0 |
| **`action`**     | <code>string</code>                      | Action name used to generate the token.                                                 | 8.0.0 |
| **`siteKey`**    | <code>string</code>                      | Site key used to generate the token.                                                    | 8.0.0 |
| **`enterprise`** | <code>boolean</code>                     | Whether Enterprise mode was requested.                                                  | 8.0.0 |
| **`platform`**   | <code>'web' \| 'ios' \| 'android'</code> | Platform that generated the token.                                                      | 8.0.0 |


#### ExecuteOptions

Options used to execute a protected action.

| Prop          | Type                | Description                                                                                                                                         | Since |
| ------------- | ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ----- |
| **`action`**  | <code>string</code> | Action name to protect. Use meaningful names such as `login`, `signup`, `checkout`, or `password_reset`.                                            | 8.0.0 |
| **`timeout`** | <code>number</code> | Optional native execution timeout in milliseconds. Android and iOS enforce a minimum timeout of 5000ms when provided. This value is ignored on Web. | 8.0.0 |


#### PluginVersionResult

Plugin version payload.

| Prop          | Type                | Description                                                 | Since |
| ------------- | ------------------- | ----------------------------------------------------------- | ----- |
| **`version`** | <code>string</code> | Version identifier returned by the platform implementation. | 8.0.0 |

</docgen-api>
