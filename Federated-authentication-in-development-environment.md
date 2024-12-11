## 1. Add an entry to the `hosts` of your PC with a redirect between `tts-dev.niaefeup.pt` to `127.0.0.1`

By adding this, every time you type `tts-dev.niaefeup.pt` on the browser, it will redirect to the `localhost` in order for us to access the `localhost` container that way.

### Linux

Add the following line to the `/etc/hosts` file:

```bash
127.0.0.1 tts-dev.niaefeup.pt
```

### MacOSX

Add the following line to the `/etc/hosts` file:

```bash
127.0.0.1 tts-dev.niaefeup.pt
```

### Windows

Follow [this guide](https://www.hostinger.com/tutorials/how-to-edit-hosts-file).