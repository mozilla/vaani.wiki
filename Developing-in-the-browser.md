Originally we were able to develop in the browser without having to flash the app to a device. However, this stopped working at some point. This page is here to keep a record of the instructions used at that time.

### Enable the Web Speech API

In order to make developing in the browser easier we can run a custom build of
Gecko. Grab yourself a clone of
[`gecko-dev`](https://github.com/mozilla/gecko-dev). Then inside the
`/configure.in` file flip the following flags:

```
MOZ_WEBSPEECH_MODELS=1
MOZ_WEBSPEECH_POCKETSPHINX=1
```

Then build via:

```bash
$ ./mach build
```

Once the build is complete you should be able to start the browser via:

```bash
$ ./mach run
```

When your browser opens you need to flip the following prefs via
http://about:config

| preference                               | type    | value |
|:---------------------------------------- |:------- |:----- |
| dom.webcomponents.enabled                | boolean | true  |
| media.webspeech.recognition.enable       | boolean | true  |
| media.webspeech.recognition.force_enable | boolean | true  |
| media.webspeech.synth.enabled            | boolean | true  |

### Local dev server

In the browser accessing the mic requests permission from the user everytime.
That is unless you're on a secure connection. In order to start the local dev
server with ssl you'll need to create some keys. Run this from the project's
root directory:

```bash
$ openssl req -newkey rsa:2048 -new -nodes -x509 -days 3650 -keyout key.pem -out cert.pem
```

To serve the `./build` directory locally using something like [`http-server`](https://www.npmjs.com/package/http-server).

Now open https://localhost:8080/ (or whatever the port was used with `http-server`) in your navigator of choice.