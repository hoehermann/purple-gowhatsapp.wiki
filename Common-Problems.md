This is a list of common problems.

* Pidgin says "restore session connection timed out", but my phone is switched on.  
On your phone, bring the WhatsApp app to front.

* "Media message download failed" over and over again.  
Manually place a file with the displayed ID into the download directory. purple-gowhatsapp does not try to overwrite existing files.

* Contacts are not synced with phone.
This is a [known limitation](https://github.com/hoehermann/purple-gowhatsapp/issues/12). Knowing your contact's phone number, you can manually add a buddy via Pidgin's menu (Contact → Add Contact). Omit the `+` and suffix with `@s.whatsapp.net`:  
![Add Buddy](https://user-images.githubusercontent.com/838331/64132121-91d29e80-cdcd-11e9-89f8-1a1e51a46aa2.png)