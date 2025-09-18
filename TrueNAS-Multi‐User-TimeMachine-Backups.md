Note: This was written for TrueNAS Core, but the menus are different in TrueNAS Scale.

## The Dataset, ACLs, & SMB Params Matter!

I had to try _several_ times with different variations, but I believe I've found a solution that works, generally.

## My Setup

- macOS 13.1 (Ventura)
- MacBook Pro 2021 (M1 Max)
- TrueNAS Core 13.0 U4

## TL;DR

You have to do things **in a different order** than what the UI would naturally direct you through.

It's also important that use use a **Dataset**, and **not a folder** within a dataset.

1. Create `tm_users` group with _Samba Authentication_ enabled
2. Create a junk user (due to a bug the very first user ever may not work)
3. Create a `<your-computer-name>` user with `tm_users` _Aux Group_ & _Samba Auth_ \
   (you can then delete the junk user)
4. Create a `TimeMachineBackups` **Dataset** with **Full Control** to `tm_users`
5. Create a `Multi-user Time Machine` SMB Share at the **Dataset's root**

You can add **additional users** for each machine that should be backed up, but they must be part of the `tm_users` group.

### 1. Time Machine Group (for ACL)

You need to create a special group for any and all devices that will connect to this Time Machine SMB share.

- Left Menu
  - Accounts (top)
    - Group
      - Add \
        - **GID**: set to 2000 or higher - so that it's not in the user range
        - **Name**: `tm_users` (up to you, but this follows convention)
        - **Samba Authentication**: ✅

### 2. Junk the Very First User

In _TrueNAS Core 13.0 U4_ the first time you create a user something isn't quite right - not all of the options are available.

So create a throwaway user, and delete it after creating the second user.

- Left Menu
  - Accounts (top)
    - Users
      - Add
        - Username: deleteme
        - Password: no1cares


### 3. Mac SMB Client User

You need a _Machine_-specific user for Time Machine.

For example: My Mac username is `aj`, but my Mac's name is 'AJ's Mac', so I'd need an `ajs-mac` user.

- Left Menu
  - Accounts (top)
    - Users
      - Add
        - Username: up to 16 characters, but **no special chars** that SMB disallows \
          (you can **ignore the warning about** 8 characters, it doesn't apply here)
        - Password: start simple, and grow - SMB has **poor special character** support \
          (should be more than 8 characters, but maybe less than 16, no spaces)
        - Auxiliary Groups: `tm_users`
        - **Samba Authentication**: ✅

**Security Warning**: services on your network may be be able to trick SMB clients - such as your Mac - into sending the password to them as plain text. This may no longer apply, but I'd be careful which SMB services you trust - and don't re-use passwords between them.

### 3b. Delete the Junk User

Now that you have a user that will have all available checkboxes and options, you can delete the junk user that doesn't.

- Left Menu
  - Accounts (top)
    - Users
      - `deleteme`
        - `>`
          - Delete

### 4. `TimeMachineBackups` Dataset

You **must** have a _Dataset_ for an SMB Time Machine, **NOT just a folder**!

- Left Menu
  - Storage (middle-top-ish)
    - Pools
      - `tank1`
        - ⋮ (triple dots on the right)
          - Add Dataset
            - Name: `TimeMachineBackups` (or as you wish)
            - Encryption: _inherit (**non-encrypted**)_ \
              (Apple Time Machine will handle its own encryption)
            - Case Sensitivity: Sensitive
            - Share Type: **Generic** (_NOT_ SMB)

### 4b. `TimeMachineBackups` ACL

You need to give **Full Control** to the `tm_users` for this Dataset.

- Left Menu
  - Storage (middle-top-ish)
    - Pools
      - `tank1`
        - `TimeMachineBackups`
          - ⋮ (triple dots on the right)
            - **Edit Permissions**
              - **Use ACL Manager**
                - Select a preset ACL: **RESTRICTED**
                - User: `root`
                - Group: **`tm_users`**
                  - **Apply Group**
                - Access Control List
                  - Permissions: **Full Control** under **Who: `group@`**
                - Save

### 5. SMB Multi-User Time Machine

You need to create a _Multi-user Time Machine_ SMB Share at the _Dataset's root_.

- Left Menu
  - Sharing (middle)
    - Windows Shares (SMB)
      - Add
        - Basic: `/mnt/task1/TimeMachineBackups`
        - Name: `TimeMachineBackups`
        - Purpose: _Multi-user time machine_
        - Advanced: Use Apple-style Character Encoding
        - Save
        - Save and Restart SMB Now

### 5b. mDNS Service Announcement

This should be on by default, but just in case, check:

- Left Menu
  - Network (above _Storage_)
    - Global Configuration
      - Service Anouncement
        - mDNS: ✅


### Testing: Finder First

You probably missed some tiny but important detail, so Time Machine probably won't work - so lets test with Finder first: 

1. open _Finder.app_
2. select _Network_ (you may need to enable _Connected servers_ in preferences)
3. select _TrueNAS_ (or whatever you called your server)
4. Connect As `<your-machine-user>` and `yourpassword`
5. You should see the `TimeMachineBackups` share

If that fails, Time Machine definitely won't work - something is majorly wrong.

### Testing: Time Machine

The moment of truth awaits!

1. open _System Preferences.app_
2. search & select _Time Machine_
3. click the <kbd>+</kbd> icon below the list
4. you should see _TimeMachineBackps on "TrueNAS.local"_ or some such
5. ... _Set Up Disk_

If this fails it will prompt you for a password again with no useful information. If it worked with Finder then it's almost certainly due to using a folder rather than a Dataset and/or not having the `tm_users` applied to the ACL with **Full Control**.

## Congrats!

You've probably just accomplished in 20 minutes what most people haven't been able to figure out for the last 20 years. It had me stumped that long.

## References

- https://support.apple.com/guide/mac-help/back-up-to-a-shared-folder-mchl31533145/mac