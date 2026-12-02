# Approved WhatsApp callers

This variant supports a primary owner, additional owners, and voice-only guests on one bot account. It answers one call at a time. The default outbound destination is the primary owner.

## Install and build

Use Hermes v0.21.6 or newer. You will need Git access to this repository, Rust 1.94 or newer, CMake, a C compiler, and a Gemini Live API key. The Hermes API server supplies owner tools when enabled. Store keys in the local Hermes environment.

Authenticate Git to access the private repository, then run:

```sh
hermes plugins install https://github.com/naveen-231006/hermes-whatsapp-voice.git --enable
hermes whatsapp-voice install --from-source
```

Build from source before pairing or starting voice. The upstream release binary implements the original single-owner behavior.

## Configure roles

In the local Hermes `config.yaml`, merge these settings into the plugin's existing configuration. Replace the placeholders with full international phone numbers, including the leading plus sign. Each number can have one role. Keep the bot account's number separate from the owner and guest numbers.

```yaml
plugins:
  entries:
    hermes-whatsapp-voice:
      settings:
        context_mode: separate
        owner_number: "<PRIMARY_OWNER>"
        additional_owner_numbers: "<ADDITIONAL_OWNER_A>,<ADDITIONAL_OWNER_B>"
        guest_numbers: "<GUEST>"
```

The primary owner and additional owners have the same Hermes tool access. Existing tool approvals still apply. If summaries are enabled, an inbound owner's summary goes to that caller. Guests have a fresh voice session with no Hermes tools, owner memory, locally stored transcripts, recordings, or summaries. Gemini Live still processes guest call audio.

If the bot hasn't paired, run `hermes whatsapp-voice pair` and scan the QR from the bot's WhatsApp account. Start or restart the sidecar with your service manager. For a foreground test, run `hermes whatsapp-voice serve`. Use `hermes whatsapp-voice status` to verify the WhatsApp and Hermes connections.

## Verify

Call the bot from the primary owner, an additional owner, a guest, and an unlisted number. Try a read-only Hermes lookup on each owner call. During the guest call, ask for access to the owner's calendar and verify the request is declined. The bot should leave the unlisted call unanswered. Confirm automatic callbacks reach the primary owner.

The standard Python and Rust suites use simulated calls. The optional live tests can use a WAV file you provide privately.
