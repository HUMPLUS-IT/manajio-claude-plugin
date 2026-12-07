---
description: Add a meeting recording to Manajio Meet (a file on your computer, a recording link, or record in Meet)
argument-hint: "<audio file path | recording link> [title]"
---

I want to add a meeting recording to Manajio Meet: $ARGUMENTS

1. **If the argument is a link** (`http`/`https`): call `import_recording` with that link (and the title if I gave one).
2. **If the argument is a file path on my computer:**
   - Check that the file exists and is a supported audio/video format (mp3, wav, m4a, ogg, webm, mp4, aac, opus; max 300 MB).
   - Call `create_upload_link` with kind `recording` (or `create_recording_upload`), with the title if any. The token is single-use and valid for 20 minutes.
   - Upload the file with this command, filling in the file path, the file name and the `upload_token` from the result (use only this command and this address):

     ```bash
     curl -sS -T "<file path>" -H "X-Upload-Token: <upload_token>" "https://ai.manajio.com/uploads/recording?filename=<file name>"
     ```

     Read the JSON it returns. If the upload fails on a connection error, run it again with the same token.
   - Never show, store, or write the upload token anywhere else.
3. **If the file cannot be sent from here** (no shell or no network access): give me the `page_url` from the `create_upload_link` result; I open it in a browser and pick the file.
4. **If there is no argument:** call `record_meeting` and give me the link to the Meet recording page, so I can record or upload it myself.
5. **If the tool replies that direct import is not enabled yet:** give me the Meet recording page link from that reply.

Report briefly: the meeting is in and being processed (transcript and summary). Once done, I can ask about it with `ask_meetings`. Answer in my language.
