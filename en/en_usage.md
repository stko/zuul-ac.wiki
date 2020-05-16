# The Zuul-AC User Manual


Zuul-AC is the digital key ring in your mobile phone.

More precicely spoken the messenger Telegram is used to get an access code from a door to open the door with that.

By that you don't need more additional software and do not need to store any further data on your mobile.

## How can I imagine such a digital key?

The wording "key" is slighty missleading, the wording "right of access" is better, as a key you can only forward, but a right you can share.

And that is, what the user get: The right to open a door. And this right he can shared with others.

## How can I open a door?
A door is represented in Telegram like a normal other user, as to see here with "Köhlers Tür"


![](asserts/en_zuul_screenshot.png)

As soon as you start a chat with that pseudo user (and you are permitted to open the door), you instandly get a QR access code. This you present to the door camera and the door opens.

It's even easier, when the **door ID as QRcode** is sticked onto the door, as this code of the demo door:

![](asserts/qr-code.png)

You scan this code with your mobile and get instandly a temporary valid QRCode to open the door. In this way you do not even have to search for the door in your contact list first.


## How to share my key?

To tell the door which other Telegram contact shall also be allowed to get in, you "share the contact to the door". How to do this?

You first select the wanted contact in your contact list, then you type on the contact name in the header

![](asserts/new_contact.png)

A new menu appears. Here you choose "Share contact"


![](asserts/new_contact_share.png)

and choose the door as receiver


![](asserts/new_contact_select_door.png) 


Finally you confirm the new contact - and from now on also the new contact (the so called follower) can open the door in the same way as you.


## How do I fetch back a key?

Simple: As soon as you chat with the door, you'll get a menu presented. Here you choose `Key Management / Return back Keys` and get a list of all followers you've lend some keys to. There you choose the contact from where you would like to fetch back the key.

After final confirmation the key is fetched back. This affects also all other followers to  who the contact has shared his key to.

But if the contact has got the key also in parallel from other users, then these keys stays with him. You can only fetch back keys which you have lend by yourself

## How can I return my keys?

You can also return keys which you have received: Go to `Key Management / Return borrowed Keys` to see the list of sponsors from who you got keys from. Select the contact of who you want to give his key back. After final confirmation his key is returned to him.

This also affects all your followers to who you've lend that key to.

Keep in mind that you can not revert this by yourself. If you'll need this key again, you'll need to ask any of the remaining owners to share the key with you again.
