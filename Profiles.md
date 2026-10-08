# Profiles

A profile is a fully isolated JettsTUI instance: its own config, keys, memory, skills, sessions, and gateway.

```bash
jettstui profile create work
jettstui -p work                # run with the profile
jettstui profile use work       # make it the default
jettstui profile list | show | describe | rename | delete
jettstui profile alias work --name w   # shortcut command
jettstui profile export work -o work.zip
jettstui profile import work.zip
jettstui profile install <distribution>   # install a shared profile distribution
```

Profiles are independent on purpose. To start a new profile from your current one, clone it at creation time with `--clone`.
