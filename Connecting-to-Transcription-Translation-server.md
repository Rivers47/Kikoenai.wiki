# Transcription/Translation

Kikoenai can generate subtitles for a work's audio by sending each track to an
ASR server you run yourself. It is off unless configured, and the button only
appears when it is.

The reference server is [asr-server](https://github.com/Rivers47/asr-server)
(a fine-tuned Whisper for Japanese ASMR), but anything implementing
`POST <base>/transcribe` works as long it returns with Content-Type in one 
of `application/x-subrip`, `text/vtt`, `text/plain`.

## Setup

Set the following environment variable, optional ones listed below:

```
KIKO_ASR_BASE_URL=http://127.0.0.1:8000
```

| Variable | |
|---|---|
| `KIKO_ASR_BASE_URL` | Required |
| `KIKO_ASR_QUERY` | Query string passed to your server. Default `format=vtt` |
| `KIKO_ASR_API_KEY` | Optional bearer token |
| `KIKO_ASR_TIMEOUT_MS` | Per track. Default 30 minutes |

## Using it

Frontend should show an extra button in
**Edit metadata → Transcribe.** Tick the tracks you want (all are selected by
default), then **Start**. Progress is reported per track and the run can be
cancelled; tracks are transcribed one at a time.

Under **Options**:

- **Query string** — merged into the server default, eg. "beam=5&lang=ja"
- **Overwrite the file if it exists** — transcribes tracks that already have a
  subtitle instead of skipping them.

## Where the files go

Next to the audio file, which is where the player looks for lyrics.

If the library folder is read-only, the subtitle goes to `lyrics/` under the
data root instead, and is served from there as though it sat beside the audio.

## Subtitle format

The response `Content-Type` decides the extension:

| Content-Type | Saved as |
|---|---|
| `text/vtt` | `.vtt` |
| `application/x-subrip` | `.srt` |
| `text/plain` | `.txt` |

Anything else is refused. `.txt` is saved but not played as lyrics — the
reference server sends `text/plain` for both `format=lrc` and `format=txt`, so
the header cannot say which arrived.
