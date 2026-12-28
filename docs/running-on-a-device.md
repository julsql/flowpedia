# Running on a phone

## USB-connected Android phone

1. On the phone: enable **Developer options → USB debugging**, plug it in, and
   accept the "Allow USB debugging" prompt.
2. Install **Expo Go** from the Play Store (no native build needed this way).
3. Make the phone reach the local API through the USB cable:

   ```bash
   adb devices                  # confirm the phone is listed/authorized
   adb reverse tcp:3000 tcp:3000   # phone's localhost:3000 -> your machine
   ```

4. Start the app and open it on the device:

   ```bash
   pnpm mobile        # then press "a" (Expo Go)
   # or, to compile and install a native build (needs the Android SDK):
   pnpm mobile:android
   ```

With `adb reverse`, the default API URL (`http://localhost:3000/api`) works as-is.

## Over Wi-Fi

The API binds to `0.0.0.0`, so it's reachable from any device on the same
network. On start it prints the LAN URL to use, e.g.:

```
Flowpedia API → http://localhost:3000/api
            LAN → http://<lan-ip>:3000/api  (set EXPO_PUBLIC_API_URL to this on your phone)
```

Point the app at that address (skip `adb reverse`):

```bash
EXPO_PUBLIC_API_URL=http://<lan-ip>:3000/api pnpm mobile
```

Then scan the QR with Expo Go (phone + Mac on the same Wi-Fi). If the phone
can't reach the API, allow incoming connections for Node in
**System Settings → Network → Firewall** (or turn the firewall off briefly to
confirm), and make sure the network isn't "client isolation"/guest mode.

## Troubleshooting

**`Unable to resolve "./metroServerLogs"` or other "Unable to resolve" errors on
start** — stale Metro cache (common after an Expo SDK upgrade or dependency
change). Clear it once:

```bash
pnpm mobile:clear   # = expo start --clear
```

After clearing once, `pnpm mobile` works normally again.
