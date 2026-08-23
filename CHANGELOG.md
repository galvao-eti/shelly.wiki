## [Unreleased]

## [1.0.0]

### Added

- shelly now can execute a command on both sides (client and server), displaying both outputs;
- Three new ouput modes: buffer (keeps sending data to the server with no prompt back, until '!save' or '!abort' is issued), password (issues a prompt for a password, not echoing input) and prompt (customized prompt, echoes input). Default mode (the original) is process, for processing commands, returning output and issuing a new shelly prompt.