# Arcade.fun 2.2.1 · 34 tools

Build and test browser games, then submit them for review with the creator’s approval.

[Connect](https://arcade.fun/mcp) · [Tool list and setup](https://github.com/FlicLabs/arcade-fun-mcp#readme) · [Publishing guide](https://arcade.fun/build-with-ai.md)

Use a client that keeps tool results private. Browse game elements with `list_elements`. Use `make_game` for editable files and a Studio link without publishing or spending credits. Anyone with the link can see the settings.

`validate_game` sends source files to Arcade. `check_build` sends the package. Neither creates a listing.

After the creator approves publication and accepts the terms, call `create_experience`, save the returned manage key securely and use it with `upload_build`. Keep the key and Studio link out of shared chats, logs and source control. Announce a version only when `experience_status` marks it `approved`.

MCP uploads use server-generated logos or your artwork. Free listings need no wallet or coin.
