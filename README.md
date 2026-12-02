# WhatsApp Voice for Hermes

A shared voice line for a small, trusted group. Call the bot from WhatsApp to talk with Hermes or have the assistant call back when something needs your attention.

## How access works

- **Owners** can talk to Hermes and use the assistant tools available to them.
- **Guests** can have a voice conversation in a separate session.
- **Automatic callbacks** go to the primary owner.

The bot answers approved callers and handles one call at a time.

## Getting started

Use an existing Hermes installation, a separate WhatsApp account for the bot, and access to Gemini Live. For owner calls to use your project's tools, enable the Hermes API server. The custom voice component builds locally and requires Rust, CMake, and a C compiler.

1. Authenticate Git for this private repository, then install the plugin and build the voice component.

   ```sh
   hermes plugins install https://github.com/naveen-231006/hermes-whatsapp-voice.git --enable
   hermes whatsapp-voice install --from-source
   ```

2. In your local Hermes configuration, set the primary owner and any additional owners or guests. Use international phone format and keep the actual values in your local configuration.

   ```yaml
   plugins:
     entries:
       hermes-whatsapp-voice:
         settings:
           context_mode: separate
           owner_number: "<PRIMARY_OWNER>"
           additional_owner_numbers: "<ADDITIONAL_OWNER>"
           guest_numbers: "<GUEST>"
   ```

3. Run `hermes whatsapp-voice pair`. On the bot's phone, open **WhatsApp → Linked devices → Link a device** and scan the QR code.
4. Run `hermes whatsapp-voice serve` and call the bot from an approved number. An owner can ask Hermes a read-only question about their project. A guest can have a voice conversation. Use `hermes whatsapp-voice status` in another terminal to check the connection. From Hermes, ask it to call you to test the primary-owner callback.

For configuration details and a full test checklist, see the [approved callers guide](docs/approved-callers.md).

## Credit

Built on the open-source [Hermes WhatsApp Voice plugin](https://github.com/ashwanthbalakrishnan5/hermes-whatsapp-voice), with added support for multiple owners and voice-only guests. Distributed under the [MIT License](LICENSE).
