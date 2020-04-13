Noted in the [Drupal 7 version issue queue](https://www.drupal.org/node/1808456):

# Q:
> I try to load info from FB to user account. But in fields display token. For example, in name's field show - [user:hybridauth:firstName].

# A:
> Try smth similar to this, it works:

```
{ "rules_change_user_info_on_creation" : {
    "LABEL" : "Change user info on creation",
    "PLUGIN" : "reaction rule",
    "REQUIRES" : [ "hybridauth", "rules" ],
    "ON" : [ "user_insert" ],
    "IF" : [
      { "hybridauth_user_created_hybridauth" : { "account" : [ "account" ] } }
    ],
    "DO" : [
      { "data_set" : {
          "data" : [ "account:field-user-name-surname" ],
          "value" : "[account:hybridauth:firstName] [account:hybridauth:lastName]"
        }
      },
      { "hybridauth_url_managed_file" : {
          "USING" : { "url" : "[account:hybridauth:photoURL]", "directory" : "hybridauth" },
          "PROVIDE" : { "file" : { "file" : "Managed file entity" } }
        }
      },
      { "data_set" : { "data" : [ "account:field-user-image:file" ], "value" : [ "file" ] } }
    ]
  }
}

```