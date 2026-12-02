# Boyfriend Camera 男友相機 (web test build)

A test build of Boyfriend Camera that runs in a phone browser. Point the rear camera at her; the app tells the photographer how to shoot, one line at a time, and takes the photo when everything is in place.

- The picture is processed on the device. Nothing is uploaded.
- Needs HTTPS (or `localhost`) so the browser allows the camera and motion sensors.
- Two scenes for now: scenery / landmark (two shots) and restaurant (one shot). The scene is switched by hand.

Run locally:

```
python3 -m http.server 8000
```

then open http://localhost:8000.

Credits: body detection by MediaPipe Pose (Apache-2.0). Voice: ElevenLabs.
