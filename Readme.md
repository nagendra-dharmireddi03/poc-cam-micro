# Camera + Device Motion Permissions: Can They Be Combined?

## TL;DR

**No.** There is no web API that merges camera and motion permissions into a single popup. Each prompt is owned by the browser/OS. The best achievable result is **one button tap that triggers both prompts back to back**, and in some cases **no prompt at all** if permission was already granted.

## Platform behavior

| Permission                              | API                                                    | Prompt?                   | Notes                                                                                         |
| --------------------------------------- | ------------------------------------------------------ | ------------------------- | --------------------------------------------------------------------------------------------- |
| Camera                                  | `navigator.mediaDevices.getUserMedia({ video: true })` | Yes, browser-level prompt | Requires HTTPS. Remembered per origin if the user chooses Allow.                              |
| Device motion (iOS Safari 13+)          | `DeviceMotionEvent.requestPermission()`                | Yes, separate prompt      | Must be called inside a user gesture (e.g. button click). Cannot be pre-granted from the web. |
| Device motion (Android Chrome, desktop) | `devicemotion` event                                   | No prompt                 | Requires HTTPS.                                                                               |

So the "two prompts" problem only exists on iOS. On Android you only see the camera prompt.

## Approaches tried (see `index.html`)

| #   | Approach                         | Expected result on iOS                                                     | Status                    |
| --- | -------------------------------- | -------------------------------------------------------------------------- | ------------------------- |
| 1   | `Promise.all([motion, camera])`  | Two separate prompts, possibly queued. Motion may be denied or rejected.   | Needs device verification |
| 2   | Camera, then motion (sequential) | Motion likely fails because the first `await` consumes the user gesture.   | Needs device verification |
| 3   | Motion, then camera (sequential) | Works: motion uses the gesture first, camera does not need one.            | Needs device verification |
| 4   | Permissions API state check      | Shows camera `granted`/`prompt`/`denied`. Motion cannot be queried on iOS. | Needs device verification |

## Recommended flow

1. On click, call motion first, then camera:

```js
button.onclick = async () => {
  const motion = await askMotion(); // needs the user gesture, so it goes first
  const camera = await askCamera(); // does not need a gesture
};
```

## Gotchas

- **HTTPS required** for both camera and motion sensors.
- **Order matters** on iOS because of user-gesture requirements.
