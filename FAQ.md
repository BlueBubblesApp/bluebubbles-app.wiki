# Frequently Asked Questions

* Do I need a macOS device for this?:
    - **Yes**
* Every time I try to connect to my server, I can't. Why?:
    - **This can happen if your macOS server does not have Full-Disk Access. Please login to your macOS device and double check in System Preferences if BlueBubbles has Full-Disk Access. The green indicator within the macOS Server App is not always a reliable indicator.**
    - **If you are not using Ngrok, and are instead using port-forwarding or your own reverse proxy, make sure your server URL includes the port number. For instance, `somedynamicdnshost.dyndns.com:1234`. Try with and without the `http://` schema**
* I am unable to create chats, why is that?
    - **If you are running macOS Big Sur, this is expected. Apple has changed the API for creating chats, and the current method is no longer accepted. If you would like to create new chats, either do it from your macOS device, or downgrade to an earlier macOS version**