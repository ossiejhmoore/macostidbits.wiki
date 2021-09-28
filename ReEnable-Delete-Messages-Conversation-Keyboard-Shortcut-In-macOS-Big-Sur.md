# The Problem

Prior to Big Sur, you could delete a conversation in Messages (iMessage on earlier releases)) using the keyboard. As a keyboard person, it is frustrating that Big Sur removed the ability to do this. To delete a conversation in macOS Big Sur, you must use the mouse for every step in the process. Specifically, you must:

- Right Click on the conversation
- Click on `Delete Conversation...`
- Click on the `Delete` option.

# The Solution

The solution is a two-part solution. As a bonus, after you do this, you can use the `tab` and `escape` keys to navigate the confirmation dialog for _any_ application. (The "yes/no", "ok/cancel", etc. dialogs.)

## Part 1 - Restore Ability to Invoke the Delete Conversation Menu Option

You can restore the previously available shortcut for deleting a conversation by adding one yourself manually. This will restore the ability to invoke the `Delete Conversation` command while in Messages.

- Open `System Preferences` then `Keyboard`.
- Click on the `Shortcuts` tab.
- Click on `App Shortcuts` option in the left pane.
- Click the `+` icon under the right pane.
- Choose `Messages` from the Application options.
- Enter `Delete Conversation...` in the Menu Title field.
- Enter your desired shortcut key. I make this what it was in the past which is `Option+Command+K`.

## Part 2 - Restore Ability to Navigate Confirmation Dialogs Using the Keyboard

The next problem is that, by default, Big Sur does not let you navigate between the buttons of confirmation dialogs using the keyboard. Here is how to change this.

> [Restore Ability to Navigate Confirmation Dialogs Using the Keyboard](https://github.com/ossiejhmoore/macostidbits/wiki/Restore-Ability-to-Navigate-Confirmation-Dialogs-Using-the-Keyboard)

# The Next (Unsolved) Problem

Woohoo! When you have a conversation selected, sanity is restored for those of us who prefer the keyboard for speed and efficiency over the slow "move > click > move > click > move > click" insanity of the mouse for simple tasks.

Now the downside. Big Sur still represents a massive regression for us. While in Messages, it is next to impossible to navigate through your messages using the keyboard. Hell, you cannot even move up and down using `up` & `down` through your conversations after clicking on one of them with the mouse! Nor can you select multiple conversations. For example, if you want to delete five different conversations, you must "click > delete > confirm, scroll, click > delete > confirm, scroll...".

So while this solution fixes one particularly annoying problem with Messages after upgrading to Big Sur, there are still miles to go before complete sanity is restored for those of us who prefer keyboard navigation.
