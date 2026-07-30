# Taption Help and Support

Taption is a paid upfront subtitle editor for iPad and iPhone. It opens and
edits SRT captions with a touch-first, frame-based video timeline.

## Auto Caption

Auto Caption creates on-device subtitle drafts. User media, subtitle text,
waveform data, Auto Caption drafts, and local diagnostics are not uploaded by
the current app build. Downloaded model resources stay in the app container and
can be removed from the Auto Caption menu.

## Editing Help

Open a video, an SRT file, or a matching video and SRT pair. Taption keeps the
subtitle editor, video preview, waveform, ruler, fixed-center playhead, clip
lane, and subtitle lane synchronized to the same project frame.

Pan or pinch the timeline from its navigation surfaces. Drag subtitle arrows to
trim start and end frames, use connected-boundary handles where available, and
use snapping to align edits with nearby subtitle, clip, cut, or playhead
boundaries.

## Support

For support, contact support@taption.app. Include the Taption version and build,
device model, iOS or iPadOS version, orientation, and a short description of
the video and subtitle workflow.

## Privacy

Taption does not create user accounts or a developer-operated cloud identity.
User-selected subtitle and video files remain on the device unless the user
explicitly exports or shares them through iOS.

The first public release is a paid upfront app with no in-app purchases,
advertising surfaces, or ad tracking. It is prepared for the App Store privacy
label Data Not Collected.

Photo Library, Speech Recognition, and Microphone permissions are requested
only when the related feature is used. Local debug logs may be stored on the
device for troubleshooting and are not transmitted by default.

## Open Source Notices

Taption bundles permissively licensed open-source components and the complete
matching license files in the app.

- Video and audio codec components include dav1d under BSD 2-Clause terms, plus
  libwebm, libvpx, and Opus under BSD 3-Clause terms.
- Voice activity detection uses libfvad under BSD 3-Clause terms, including its
  WebRTC-derived attribution and patent notice.
- Noise reduction uses WebRTC audio processing. The bundled notices also cover
  Abseil, RNNoise, and applicable patent notices.
- WhisperKit from Argmax OSS 1.0.0 runs speech recognition under the MIT
  License. Its notices cover Apache 2.0 swift-transformers-derived code.
  Downloaded OpenAI Whisper model code and weights are MIT-licensed.
- Speaker diarization uses Taption first-party code and does not bundle an
  external diarization model.
