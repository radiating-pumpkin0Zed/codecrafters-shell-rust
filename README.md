# Rust shell

My implementation of the [CodeCrafters Build Your Own Shell challenge](https://app.codecrafters.io/courses/shell/overview). It reads one command at a time, parses quoted arguments and runs built-ins or external programs on Unix.

## Run locally

Use a Unix environment with Git, Cargo and Rust 1.91 or newer. The [manifest](Cargo.toml) sets the minimum Rust version. Executable lookup uses Unix permission bits.

```sh
git clone https://github.com/radiating-pumpkin0Zed/codecrafters-shell-rust.git
cd codecrafters-shell-rust
cargo run --locked
```

## Try the shell

At the shell prompt, enter these commands one at a time.

```sh
type echo
echo "two words"
pwd
cd ..
pwd
type ls
ls
exit
```

Expect `echo is a shell builtin` followed by `two words`. The second `pwd` should show the parent directory. If `ls` is on your `PATH`, the shell prints its location and then runs it.

## How it works

The [implementation](src/main.rs) splits input into arguments while tracking single and double quotes. It maps the result to a command and handles five built-ins directly.

| Command | Behavior |
| --- | --- |
| `echo` | Print arguments separated by spaces |
| `type` | Identify a built-in or locate an executable |
| `pwd` | Print the working directory |
| `cd` | Change the shell’s working directory |
| `exit` | End the session |

Changing directories happens inside the shell so the next command sees the new location. For other commands, the shell searches directories in `PATH`, checks execute permissions and starts a child process.

## Current limits

Use plain `exit` to quit. End-of-input can leave the prompt looping, so avoid piping scripts into this version. Empty quoted arguments are dropped. Pipes and output redirection are outside the implemented subset.
