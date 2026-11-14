# Control Room

One page that opens all three tools:

- Landing Page Engine: https://attiqbaig1.github.io/landing-page-engine/
- Realtor Demos: https://realtordemos.online/?dashboard
- Clinic Demos: https://websitedemos.space/?dashboard

One master password unlocks the other two dashboards. Their passwords are stored here only in encrypted form (AES-GCM with a key derived from the master password by PBKDF2) and are handed to the embedded dashboards with postMessage.
