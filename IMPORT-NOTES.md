# socialtap-desktop

Source snapshot: source.zip (extract to work on the project). File hashes are in source-manifest.json. AGENTS.md records the required commit-and-push workflow.

Use source.zip for the current source. The other archives preserve earlier snapshots. Version 1.2.1 sends the computer name from Electron and the application name from the web client when requesting SocialTap authorization. All 48 desktop and web tests passed. The Windows installer and portable build are distributed through GitHub Releases. Deploy the updated worker from source.zip at the registered web origin for browser-only sign-ins.
