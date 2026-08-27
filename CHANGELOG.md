## [Unreleased]

## [1.0.0]

### Added

- shelly now can execute a command on both sides (client and server), displaying both outputs;
- Three new ouput modes: buffer (keeps sending data to the server with no prompt back, until '!save' or '!abort' is issued), password (issues a prompt for a password, not echoing input) and prompt (customized prompt, echoes input). Default mode (the original) is process, for processing commands, returning output and issuing a new shelly prompt.

### Changed

- shelly now doesn't show output if the response begins with '!';
- Now every type of response (shelly "native" commands, processResponse custom function injection and server response) returns JSON, standardizing it.
- Another standardization: response types are always expected to be JSON, with a response attribute. Since custom processing - and therefore DOM manipulation - is possible, there's no reason why shelly should jump trough hoops to detect response types.
- shelly's config definition has been simplified: removed the unnecessary JSON.stringify -> JSON.parse routine.

### Fixed

- No more `undefined` outputs: shelly now doesn't show output if it detects an empty response (204);