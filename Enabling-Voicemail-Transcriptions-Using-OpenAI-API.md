FS PBX can automatically transcribe voicemail messages using OpenAI's Whisper API, delivering high-quality transcriptions directly to users' email inboxes. This guide covers configuration and recommended models.

* * * * *

Prerequisites
-------------

-   **FS PBX version 0.9.55** or later

-   An [OpenAI account](https://platform.openai.com/signup) and an API key

* * * * *

Step 1: Obtain Your OpenAI API Key
----------------------------------

1.  Sign up or log in at [OpenAI Platform](https://platform.openai.com).

2.  Go to the [API keys section](https://platform.openai.com/api-keys).

3.  Create a new secret key or copy an existing one.

    > **Important:** Keep your API key secure---do not share it.

* * * * *

Step 2: Configure FS PBX
------------------------

1.  **Edit Your `.env` File**\
    Open your `.env` file (usually at the root of your FS PBX installation) and add your OpenAI API key:

    ini

    CopyEdit

    `OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

2.  **Save and close** the `.env` file.

3.  **Run the Config Cache Command**\
    After editing your `.env` file, you must run:

    arduino

    CopyEdit

    `php artisan config:cache`

    This will refresh the configuration and ensure FS PBX recognizes your updated API key.

* * * * *

Step 3: Set Default Transcription Provider and Model
----------------------------------------------------

1.  Go to **Default Settings** in the FS PBX admin panel.

2.  Find or create the following settings:

    -   `transcribe_provider`: Set value to `openai`

    -   `openai_transcription_model`: Set value to your preferred model (see below)

#### Supported Models

| Model | Description |
| --- | --- |
| gpt-4o-transcribe | Best quality, highest accuracy |
| gpt-4o-mini-transcribe | Fast/cheap, slightly less accurate |
| whisper-1 | Good quality, legacy model |

> **Note:** The system will default to `whisper-1` if no model is specified.

* * * * *

Step 4: Test Your Configuration
-------------------------------

1.  Leave a voicemail on any extension.

2.  The system should automatically generate a transcription and include it in the voicemail notification email.

* * * * *

Troubleshooting
---------------

-   **No transcription in email?**

    -   Double-check your API key in `.env` and that it has no extra spaces.

    -   **Make sure you ran** `php artisan config:cache` **after editing `.env`.**

    -   Ensure `transcribe_provider` is set to `openai` in Default Settings.

    -   Make sure the extension's voicemail notifications are enabled.

-   **Transcriptions slow or not accurate?**

    -   Try upgrading to `gpt-4o-transcribe` for the best quality.

    -   For faster/cheaper transcriptions, use `gpt-4o-mini-transcribe`.

* * * * *

Security Note
-------------

-   Your OpenAI API key is stored securely in `.env`.

-   FS PBX **never shares your key externally**---it is only used server-side to transcribe your voicemails.