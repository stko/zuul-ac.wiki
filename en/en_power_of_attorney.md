# Access for Support Services by Power of Attorney 


Maths makes it work: With Zuul you can give support services access to your door or parcel services access to your paket station **without** negotiate this with the service before or hand him over any data.

This assumes that you trust that provider so far as that his employees are allowed to open your door at any time, as this function is primary foreseen for support services and so not restricted by some other rules. It would be silly if you would need medical support at 11:00 pm, but the door has already closed at 10:00 pm...

So to let them in, the process would be that you place at your door your door qrcode **and** the notice, that this door is allowed to be opened by service xyz.

When now the service reads the notice, he scans the door code with a [special web app](https://stko.github.io/zuul-ac/sc/servicescan.html) and opens the door with a QRCode, which authorise him as an employee of that service.

So from the service perspective you can say: You do not need to know all these doors - the doors knows you..


## The technique behind

The expert probably wants to know, how this procedure works, so here's the pseudo- scientific explanation:

As not otherways expected, its based on a public key method, more in detail on elliptic curves to keep the keys short to let the generated barcodes still be readable on tiny mobile phone displays.

We have three actors: The door, the employee and the support service. All three are represented as messenger contacts, the door and the service are zuul bots. The Door and the service bot both have a name, the employee has a messenger internal id.

When Zuul is been started the first time at the support service, a public/secret NIST192p key pair is generated (key <sub> public</sub> / key <sub>secret</sub>) and a hash (the first 10 chars of a  SHA1) of the support service name (hash <sub>Service</sub>)

The service then publish the hash <sub>Service</sub> and key <sub> public</sub> e.g. on his webpage as *Certificate*

The user who wants to authorise this service then downloads the *Certificate* from the webpage and adds it into his door configuration

These are the preparations.

If now the employee stands in front of the door and wants to open it, he scans the door code with the [Zuul-Certificate-App](https://zuul-ac.github.io/sa). This scan app does nothing else as to filter the door bot name out of the scanned code to sent this to the zuul-bot of the support service.
The service Zuul bot take this as command to generate a power of attorney:

+ he knows the employee, because the request comes from his mmobile phone, so his user id is packed into a hash <sub>Employee</sub>
+ also the name of the door is transformed into a hash<sub>Door</sub>
+ the actual time is packed into a timestamp
+ and the hash <sub>Service</sub> is added
+ all this is finally *digital signed* with the key <sub>secret</sub>


So the final packet contains the following data:
* **who** (hash <sub>Employee</sub>)
* wants  **when** (time stamp)
* to open **which** door (hash <sub>Door</sub>)
* and is **authorized** (*Signature*)
* by **who** (hash <sub>Service</sub>)


This data packet is then transformed into a qr code and sent to the mobile of the employee. He presents the code to the door camera, and the door zuul bot investigates:
* by the hash <sub>Service</sub> he checks if that service is stored and so permitted at all
* if yes, it's validated by the *signature* if the data packet comes from that service
* by the hash <sub>Door</sub> its checked, if this power of attorney is made for this door
* and finally the timestamp shows, if the authorisation is from now or already old.

When all conditions match, the door will be opened

The hash <sub>Employee</sub> is not used for authorisation, but the door could log this to record who was there. The hash is anonymous, so no personal data is kept.