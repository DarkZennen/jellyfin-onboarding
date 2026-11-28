# Using Authentik for invites

If you run [Authentik](https://goauthentik.io/), it can replace Wizarr
for account creation. People get one account that works in Jellyfin
(through LDAP) and in any other app you connect to Authentik, such as
Immich or Nextcloud.

This wizard doesn't care which system creates the account. It sends the
invite code to whatever URL you set in `INVITE_URL_TEMPLATE`.

## How the flow works

1. You create an invitation in Authentik.
2. You send people `https://<this-wizard>/?invite=<invitation-id>`.
3. They see your branded welcome screen. Tapping **Accept Invite**
   opens Authentik's sign-up form in a new tab, with the invitation
   already applied.
4. They choose a username and password. Authentik creates the user and
   adds them to your Jellyfin group.
5. Back in the original tab, the wizard continues with device detection,
   install steps and server setup. They sign in to Jellyfin with their
   new Authentik username and password.

## Prerequisites

- Jellyfin is connected to Authentik through the
  [LDAP-Auth plugin](https://github.com/jellyfin/jellyfin-plugin-ldapauth)
  and an Authentik LDAP outpost. Without this, Jellyfin won't recognise
  accounts created in Authentik.
- A group in Authentik for Jellyfin users (this guide calls it
  `jellyfin-users`), used in the LDAP plugin's user filter.

## Authentik setup

1. **Create the enrollment flow.** Under **Customization → Blueprints**,
   find **Example - Invitation-based Enrollment**, enable it and apply
   it. This creates `default-enrollment-flow` and its stages.
2. **Put new users in your Jellyfin group.** Under **Flows and Stages →
   Stages**, edit the flow's **User Write** stage. Set **User type** to
   Internal and **Group** to `jellyfin-users`.
3. **Require an invitation.** Edit the flow's **Invitation** stage and
   turn **off** "Continue flow without invitation". Otherwise anyone who
   finds the URL can sign up.
4. **Optional: send people back here when they finish.** If your
   Authentik version has a **Redirect** stage, add one at the end of the
   flow that points to `https://<this-wizard>/`. Without it, people just
   switch back to the wizard tab, which keeps going on its own.

## Wizard setup

Set `INVITE_URL_TEMPLATE` to your Authentik address and flow slug:

```
INVITE_URL_TEMPLATE=https://auth.yourdomain.com/if/flow/default-enrollment-flow/?itoken={code}
```

`{code}` is replaced with the invite code from the wizard's URL. When
`INVITE_URL_TEMPLATE` is set, `WIZARR_URL` is ignored.

## Sending an invite

1. In Authentik, go to **Directory → Invitations → Create**. Choose
   `default-enrollment-flow`, turn on **Single use** and set an expiry.
2. Copy the invitation's ID, which is the UUID after `itoken=` in the
   link Authentik shows.
3. Send `https://<this-wizard>/?invite=<that-id>`.

The QR code on the welcome screen points at the same Authentik sign-up
link, so people can scan it to create their account on their phone.

## Moving existing Wizarr users

People Wizarr created have **local** Jellyfin accounts. For each one,
create an Authentik user with the **same username**, then in Jellyfin
open that user's settings and switch **Authentication Provider** to
LDAP. Their watch history and settings stay as they are.
