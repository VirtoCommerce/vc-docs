# Sign-in Log

The Platform now keeps a durable record of every successful and failed sign-in attempt including sessions started through **Login on behalf**. 

The following logs are recorded:

| Entry point | What is recorded | 
|-------------|------------------|
|Back office sign-in and sign-out | Success <br> Wrong password <br> Unknown user name <br> Locked-out account <br> Sign-out | 
| Token endpoint, password grant | Success <br> Wrong password <br> Unknown user name <br> Locked-out account <br> Password login disabled <br> Expired password | 
| External identity provider (SSO) | Success and failure with the provider name |
| Login on behalf | Grant <br> Revert back to the operator <br> Denied attempt <br> Attempt against a user that does not exist |
| MFA code step | Success <br> Wrong code <br> Too many wrong codes <br> Code unavailable <br> Expired or invalid session |
| [Passkey](../passkeys/overview.md) sign-in | Success <br> Failure |

!!! note
    When [MFA](../mfa/overview.md) requires a code, a sign-in writes two records: the password step with a **Requires two factor** outcome, and the code step with the **MFA** sign-in type and its real outcome. Only the code step counts toward the summary widgets, so a completed sign-in is not counted twice.

Starting with Platform 3.1123.0, a sign-in with a [method that is off](sign-in-methods.md) for the account is recorded with its own reason:

| Reason | Description |
| --- | --- |
| **Method turned off** | The method was turned off for this account. |
| **Method off for the account type** | The method is off by default for the account type. |

Admin AngularJS shows these reasons as `SignInMethodDisabled` and `SignInMethodDisabledByDefault`.

![Sign-in with a method that is off](media/sign-in-log-method-turned-off.png){: style="display: block; margin: 0 auto;" }

To view the sign-in log:

1. Click **Security** in the main menu.
1. In the next blade, select **Sign-in log**.
1. View the logs for the past 30 minutes, 1 hour, 24 hours, and 7 days. 
1. The widgets display a short summary of sign-ins, failed attempts, signed in users, and logs on behalf of other users. The widgets are clickable:

    ![Sign-in log](media/sign-in-log.png){: style="display: block; margin: 0 auto;" }

1. Click any widget to see a detailed log:

    ![Detailed log](media/sign-in-details.png){: style="display: block; margin: 0 auto;" }

Each record carries the date, the user name as it was typed, the outcome, the failure reason if any, the sign-in type, the operator for on-behalf rows, IP address, host, user agent, store and member. Names are stored as they were at the time, so a later rename does not rewrite history. Deleting a user account does not delete their records.

To send sign-in attempts to a SIEM, subscribe to `UserSignInAttemptEvent` in the Event Bus module.

![Readmore](media/readmore.png){: width="25"} [Send logs and sign-in events to your SIEM](/platform/developer-guide/latest/Fundamentals/Logging/extended-logging#send-logs-and-sign-in-events-to-your-siem)

## Sign-in types in Admin Shell

In [Admin Shell](../admin-shell/overview.md) 3.1101.0 and higher, the **Sign-in type** filter of the sign-in log lists the Platform sign-in types and the types added by installed modules: passkey sign-in from the [Passkeys](../passkeys/overview.md) module, one-time code sign-in from the [OTP](../otp/overview.md) module, and **Two-step verification (MFA)** from the [MFA](../mfa/overview.md) module. A module's type appears only while the module is installed.

![Sign-in type filter in Admin Shell](media/sign-in-log-types-admin-shell.png){: style="display: block; margin: 0 auto;" }

Sign-in types show translated names in the filter, the **Sign-in type** column, and the record details. For example, the stored value **Logout** shows as **Sign-out**. Saved filters and links keep working, because the filter still uses the stored values.

## Settings

To open the **Sign-in log** settings:

1. Click **Settings** in the main menu.
1. In the search field of the next blade, type **Sign-in log** to find the settings related to the feature.
1. In the next blade, configure the following settings:

    ![Sign in log](media/sign-in-log-settings.png){: style="display: block; margin: 0 auto;" }

1. Click **Save** in the toolbar.

Your modifications have been applied.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../active-sessions">← Managing active sessions</a>
    <a href="../settings">Settings →</a>
</div>
