Onboarding:

1. Currently, we have "!phone" command, and now it is available when "Console" chat is opened. 
But if the user will run "!phone" without setting the password before it can lead to inconsistent state.

> Since we control boarding flow entirely, we can make commands available as necessary (ie introduce !phone at a later date)- should we allow the command api to introduce/remove commands at whim?

2. The user can send "!phone" command and ignore "phone" request, in the result, he will see incoming request even if he has already
set phone number. Is it fine?

> not really, do we need !phone command during the onboarding process at all?

3. Should we count and limit attempts to confirm code from SMS?

> yes, limit of 5 every 30 minutes

4. Validation of the password, can it be empty?

> should be 6 characters minimum, implemented in command validation

5. Should text input be multiline when a message can not fit into it?

> whatsapp and facebook messenger does this, so we should too.

Accounts list:

1. Maybe it will be better to show phone number or give the option to add a name to the account because it hard to see the difference between accounts now.

> yes it should be names if it exists, at the moment we can't edit our own profile at all :) 

<img width="200" src="http://i66.tinypic.com/ivlflv.png" />

Chats:

1. Should drawer be available in chats?

> yes