# Tue, Jul 11, 2017

* **handled** transferring of A-Frame properties on Google Analytics
* **filed** [issue `aframevr/aframe-site` #439](https://github.com/aframevr/aframe-site/issues/439): `Cannot install Node dependencies with npm5 because of "node-pre-gyp" bug`
* **opened** [PR `aframevr/aframe-site` #440](https://github.com/aframevr/aframe-site/pull/440): `do not use "package-lock.json" (workaround for "node-pre-gyp" bug on npm5: mapbox/node-pre-gyp#298) (fixes #439)`


# Sun, Jul 2, 2017

* **reviewed** [PR `aframevr-userland/aframe-cli` #53](https://github.com/aframevr-userland/aframe-cli/pull/53#discussion-diff-125119103R57): `Updates project manifest with recorded video`
* **updated** [PR `sindresorhus/awesome-lint` #17](https://github.com/sindresorhus/awesome-lint/pull/17) (per review feedback): `Use closest "package.json" to override default config settings from "config.js"`
* **reviewed** [PR `aframevr-userland/aframe-cli` #53](https://github.com/aframevr-userland/aframe-cli/pull/53/files) (again): `Updates project manifest with recorded video`


# Tue, Jun 20, 2017

- **presented** in weekly internal Mozilla VR/AR video-conference team meeting the initial prototype of an A-Frame Statistics dashboard (backed by real data)
    - [<img width="400" src="https://ipfs.io/ipfs/QmaLySQY5M373SPydSHqj24Mp7xPSFa2TEk9CafTrWFDUd/" alt="Screencast of A-Frame Statistics dashboard (initial alpha version)">](https://ipfs.io/ipfs/QmaLySQY5M373SPydSHqj24Mp7xPSFa2TEk9CafTrWFDUd/)
- **commented** with [pointers for addressing issues](https://github.com/googlevr/webvr-polyfill/pull/264/files#r123132384) in [PR `googlevr/webvr-polyfill#264`](https://github.com/googlevr/webvr-polyfill/pull/264): `fix webvr polyfill for chromium/rift (fixes #263)`
- **reviewed** [PR `googlevr/webvr-polyfill#261`](https://github.com/googlevr/webvr-polyfill/pull/261#pullrequestreview-45311669): `Use clientWidth/clientHeight instead of window.innerWidth/window.innerHeight`


# Mon, Jun 19, 2017

- **built** an [HTTP REST API](https://index-api.aframe.io/) for submission of A-Frame sites/scenes/works to the _**A-Frame Index**_
    - currently supported: submission via site URL, W3C Web-App Manifest URL, JSON blob
    - if a site does not have a Manifest, a manifest is synthesised from the document's `<title>`/`<meta>` tags and favicons (i.e., `link[rel~="icon"]` tags)
   - repeated submissions of manifests are recorded (audit-trail history) and deduplicated as single unique "works" (keyed by manifest URL)
    - [<img width="400" src="https://i.vimeocdn.com/video/640984200_1280x754.webp" alt="Screencast of A-Frame Index REST API (submission flow via cURL POST)">](https://vimeo.com/222446499)
- **prototyped** an initial version of an A-Frame Statistics dashboard (backed by real data); built with the intention of kickstarting discussions of public-facing aggregated stats for A-Frame
    - [<img width="400" src="https://ipfs.io/ipfs/QmaLySQY5M373SPydSHqj24Mp7xPSFa2TEk9CafTrWFDUd/" alt="Screencast of A-Frame Statistics dashboard (initial alpha version)">](https://ipfs.io/ipfs/QmaLySQY5M373SPydSHqj24Mp7xPSFa2TEk9CafTrWFDUd/)
    - [<img width="400" src="https://i.vimeocdn.com/video/640975182_1280x765.webp" alt="Screencast of A-Frame Statistics dashboard (initial alpha version)">](https://vimeo.com/222441105)


# Wed, June 14, 2017

- **scheduled** projects on the [Roadmap calendars](https://beta.onroadmap.com/team/webvr) with some tasks for today
- chat with Casey about Monkey Bars and his [`follow-spline` component](https://github.com/caseyyee/aframe-follow-spline-component), and headless GIF/video recording (for animated thumbnails/previews on Monkey Bars)
- **emailed** manager re: interview scheduling
- **emailed** recruiter re: upcoming, rescheduled interview
- **emailed** interviewing manager + recruiters re: interview questions and topics/domains
- **scheduled** projects on the [Roadmap calendars](https://beta.onroadmap.com/team/webvr) with some more tasks for the next several days


# Tue, June 13, 2017

- **reviewed** [PR `aframevr/aframe#2751`](https://github.com/aframevr/aframe/pull/2751) again, per latest changes: `handle vrdisplaypresentchange when triggering enter/exit VR outside aframe (fixes #2614)`
- **closed** [issue `aframevr/aframe-site#420`](https://github.com/aframevr/aframe-site/issues/420) and [commented that the issue has been resolved](https://github.com/aframevr/aframe-site/issues/420#issuecomment-308321950): `Add Mozilla logo to sidebar on Docs/secondary page`
- **filed** [issue `aframevr/aframe#2771`](https://github.com/aframevr/aframe/issues/2771): `"npm install aframe@5.0.0" fails: fetchPackageMetaData error: pathspec 'a02a8089b' did not match any file(s) known to git.`
- **filed** [issue `aframevr/aframe#2773`](https://github.com/aframevr/aframe/issues/2773): `Point to moved dependency in package.json: "@tween/tween.js" (instead of "tween.js")`
- **opened** and **merged** [PR `aframevr-userland/aframe-cli#34`](https://github.com/aframevr-userland/aframe-cli/pull/34): `Improve handling of sub-packages`
    - [<img width="400" src="https://i.vimeocdn.com/video/639858486_1280x650.webp" alt="Screencast of aframe-cli: Improve handling of sub-packages (PR aframevr-userland/aframe-cli#34)">](https://vimeo.com/221560261)
- **commented** on [issue `aframevr/aframe#2769`](https://github.com/aframevr/aframe/issues/2769#issuecomment-308386487): `Daydream controller doesn't work and entering VR mode throws a critical error`
- **filed** [issue `aframevr-userland/aframe-cli#35`](https://github.com/aframevr-userland/aframe-cli/issues/35): `have "npm run release" update version in root "package.json"`
- **opened** and **merged** [PR `aframevr-userland/aframe-cli#36`](https://github.com/aframevr-userland/aframe-cli/pull/36): `bump packages`


# Mon, June 12, 2017

- **reviewed** [PR `aframevr/aframe#2751`](https://github.com/aframevr/aframe/pull/2751): `handle vrdisplaypresentchange when triggering enter/exit VR outside aframe (fixes #2614)`


# Thu, June 8, 2017

- **filed** [issue `WebVRRocks/webvrrocks#255`](https://github.com/WebVRRocks/webvrrocks/issues/255): `Include photos from "xrpics" repo`
- **updated** [PR `mozilla/qbrt#56`](https://github.com/mozilla/qbrt/pull/56) with code changes to address toggling DevTools multiple times; made code dry
    - [<img width="400" src="https://i.vimeocdn.com/video/639034261.webp?mw=1920&amp;mh=1080&amp;q=70" alt="Screencast of qbrt: add keyboard shortcuts (PR mozilla/qbrt#56)">](https://vimeo.com/220904063)
- **filed** [issue `mozilla/qbrt#100`](https://github.com/mozilla/qbrt/issues/100): `allow DevTools to be pinned to the browser window (bottom or right)`
    - [<img width="400" src="https://user-images.githubusercontent.com/203725/26957291-debc7f96-4c78-11e7-918a-5c19b5fabf05.png" alt="Screencast of qbrt: add keyboard shortcuts (PR mozilla/qbrt#56)">](https://vimeo.com/220904063)
- **commented** to [ask a question and ask for the URL of the problematic demo](https://github.com/aframevr/aframe/issues/1906#issuecomment-307300353) on [issue `aframevr/aframe#1906`](https://github.com/aframevr/aframe/issues/1906): `webkit-playsinline not working in iOS10`
- **commented** to [provide an answer and ask follow-up questions](https://github.com/googlevr/webvr-polyfill/issues/258#issue-234318846) for [issue `googlevr/webvr-polyfill#258`](https://github.com/googlevr/webvr-polyfill/issues/258): `vrdisplayconnect event fires on unused shim VRDisplay`
- **commented** to [suggest possible solutions](googlevr/webvr-polyfill/issues/255) of supporting lazy-loading the WebVR Polyfill in [issue `googlevr/webvr-polyfill/issues/255`](https://github.com/googlevr/webvr-polyfill/issues/255#issuecomment-307305252): `Asynchronous lazy loading`
- **commented** to [ask methods of toggling debug mode](https://github.com/googlevr/webvr-polyfill/issues/250#issuecomment-307305998) in [issue `googlevr/webvr-polyfill#250`](https://github.com/googlevr/webvr-polyfill/issues/250): `Expose debugging values`
- **commented** to [mention Wake Lock API and agree with temporary workaround](https://github.com/googlevr/webvr-polyfill/issues/169#issuecomment-307307025) in [issue `googlevr/webvr-polyfill#169`](https://github.com/googlevr/webvr-polyfill/issues/169): `Calling VRDisplay.requestPresent causes autoplaying video elements to stop playing on iOS devices`
- **commented** to [clarify issue and provide possible solutions](https://github.com/googlevr/webvr-polyfill/issues/83#issuecomment-307309528) in [issue `googlevr/webvr-polyfill/issues/83`](https://github.com/googlevr/webvr-polyfill/issues/83)


# Wed, June 7, 2017

- **created** a [spreadsheet of browser-support data in A-Frame for the WebVR API on Android and iOS devices](https://docs.google.com/spreadsheets/d/1oZdSMQ4SmmUJdfYccE2MP2fgKMe95fYhVKYS78326zk/pubhtml), with and without the [WebVR Polyfill](https://github.com/googlevr/webvr-polyfill) ([editable version here](https://docs.google.com/spreadsheets/d/1oZdSMQ4SmmUJdfYccE2MP2fgKMe95fYhVKYS78326zk/edit)) (per [this comment in PR `aframevr/aframe#2700`](https://github.com/aframevr/aframe/pull/2700#issuecomment-306912030))
- **commented** to [recommend closing](https://github.com/aframevr/aframe/pull/1671#issuecomment-306971688) [PR `aframevr/aframe#1671`](https://github.com/aframevr/aframe/pull/1671): `Replace budo with browserSync`
- **updated** [PR `mozilla/qbrt#56`](https://github.com/mozilla/qbrt/pull/56): `add keyboard shortcuts for toggling the Dev Tools and reloading the browser window`
    - [<img width="400" src="https://i.vimeocdn.com/video/639021896.webp?mw=1920&amp;mh=1080&amp;q=70" alt="Screencast of qbrt: add keyboard shortcuts (PR mozilla/qbrt#56)">](https://vimeo.com/220894157)
- **reviewed** [PR `googlevr/webvr-polyfill#259`](https://github.com/googlevr/webvr-polyfill/pull/259): `Expose InstallWebVRSpecShim`
