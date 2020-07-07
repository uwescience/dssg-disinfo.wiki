# How to setup github

In order to use github on tapas, you will need put some credentials for github
in your home directory on tapas. Because tapas isn't a machine that you control,
it's best to use what is called a Personal Access Token. This is basically a
password that works for your account but only for certain operations (like git
push). This way, you can use your OAuth token to log into git from tapas without
putting your full github password or credentials on tapas.


## Create an OAuth token

In order to create an OAuth token, you will have to start by logging into your
github account. Once you have done this, go to `https://github.com/<username>`
where `<username>` is your github username.

From this page, you should see a small icon in the upper-right corner of your
browser window that shows a user/account drop-down menu when you click on it.
From this menu select "Settings" from this list to go to your settings page.

The settings page (should be `https://github.com/settings/profile`) lists
various categories of settings in a vertical list on the left. At the very
bottom of this list should be a category "Developer Settings". Click on this
link, which should take you to `https://github.com/settings/tokens`.

On the developer settings page, click on the link, again at the bottom on the
left, that says "Personal access tokens". This will bring up a page that will
have, near the rop right a button labeled "Generate new token". Click this
button.

At this point you should have a list of options and a space to put a
comment. For the comment, put something about "tapas" (so that you can remember
what this token is for later). Make sure to click the very first checkbox, which
should enable all of the "repo" related actions. This will essentially give you
permission to interact with repos while on tapas, but not to edit your user
account or account details.

Once you have created the token, you will be taken to a page that shows the
token next to a green check-mark. This is the **only** time that you will be
able to see this token, so make sure to copy it. Once you've copied it into your
copy-paste buffer, log into tapas and edit the file `~/.gitconfig`. There may
already be some settings in this file, but you will want to make sure that the
following is at the top of the file:

```
[user]
	name = <github-username>
        email = <email-address>
	password = <personal-access-token>
[push]
        default = simple
[credential]
	helper = store
```

Make sure to save this file, then open a different file:
`~/.git-credentials`. This file should contain just one line:

```
https://<username>:<personal-access-token>@github.com/
```

Once you've saved this file, you should be able to use git commands for your
github account without needing a username or password. Whenever you decide that
you don't need tapas to have access to your github anymore, you can go back to
the Personal Access Tokens section of your github settings and disable the tapas
access token.
