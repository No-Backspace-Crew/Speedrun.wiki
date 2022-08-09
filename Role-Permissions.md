= Overview =
The AWS IAM role's trust policy defines which GitHub user, organizations and teams can assume the role.  Changing permissions is a two step process.  After modifying the trust policy in IAM, sync the permissions with Speedrun.

= Account linking role =
The `speedrun-account-and-role-linking` role is used for linking an AWS account to Speedrun.  To register or delete a link, your GitHub username must be one of the allowed ExternalId's.

= Speedrun roles =
Speedrun roles must be named with the prefix `speedrun-` By default, any username, organization or team listed in the allowed ExternalId's of the Account linking role can assume the Speedrun role (Even without syncing).  To change who can assume the role, set the allowed ExternalId's in the role's trust policy and sync it.