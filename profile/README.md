# WebRTC for Node.js

We build open source packages that bring WebRTC data channels to Node.js, with the
same API as browsers.

| Project | What it does |
| --- | --- |
| [**webrtc**](https://github.com/webrtc-node/webrtc) | `RTCPeerConnection` and `RTCDataChannel` for Node.js, with prebuilt binaries for Linux, macOS and Windows |
| [**trpc-webrtc-link**](https://github.com/webrtc-node/trpc-webrtc-link) | tRPC v11 over WebRTC data channels |

```sh
npm install @webrtc-node/webrtc
```

[Get started](https://github.com/webrtc-node/webrtc#quick-start) ·
[Documentation](https://github.com/webrtc-node/webrtc/tree/main/docs) ·
[npm](https://www.npmjs.com/org/webrtc-node) ·
[Report a security problem](https://github.com/webrtc-node/webrtc/security/policy)

The `libdatachannel`, `libjuice` and `usrsctp` repositories are forks with the
transport changes that our releases use.
[The development guide](https://github.com/webrtc-node/webrtc/blob/main/docs/development.md)
lists each change. Many thanks to the authors of the original projects.
