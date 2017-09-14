Icecast.js tries to make its integration as compliant as possible to the W3C specifications of the [`HTMLMediaElement`](https://dev.w3.org/html5/spec-preview/media-elements.html) (the <audio> tag) so it can be used seamlessly with other libraries and CSS rules.

However, some features and configurations are very specific to Icecast streaming and makes some extra attributes, properties and events necessary.

## New attributes

| Field                 | Value   | Instead of   | Description   |
|---                    |---      |---           |---            |
| `icecast-autoplay`    | `none`  | `autoplay`   | Auto start stream's playback as soon as possible. |

## New events

### Event types

#### PlaylistEvent


| Name                 | Type   | Instead of   | Description   |
|---                   |---      |---           |---            |
| `parsedPlaylist`     | `none`  | `autoplay`   | Auto start stream's playback as soon as possible. |
