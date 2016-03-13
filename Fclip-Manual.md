`fclip` is a command-line clipboard for the filesystem. It allows to use a terminal to manipulate files much
like in a GUI file manager, but in a more powerful and versatile way.

## Usage
```fclip [<options>] <command> [<command-options>]```

Options are:
* `-h`, `--help`  
display help and exit
* `-v`, `--verbose`  
explain what is being done

The following commands are available:
* [`add`](#add-command) ­– add files to the clipboard
* [`clear`](#clear-command) – clear the clipboard
* [`each`, `foreach`](#each-command) – perform actions for each file in the clipboard
* [`ls`, `list`](#ls-command) – show info about files in the current directory
* [`help`](#help-command) – get help about a command
* [`remove`, `rm`](#rm-command) – remove files from the clipboard
* [`stash`](#stash-command) – temporarily save and restore the clipboard's contents
* [`status`](#status-command) – show info about the clipboard

### `add` command
```fclip add [-r] [<files>...]```

This command adds one or more file paths to the clipboard. The paths remain in the clipboard until manually
removed.

The `-r` (`--recursive`) option marks the specified files and directories as ‘recursive’. Contents of
such directories will be processed recursively when the [`foreach`](#each-command) command is executed.

If no file paths are specified as arguments, a list of paths is expected on the standard input, one file
per line.

### `clear` command
```fclip clear```

Removes all file paths from the clipboard.

### `each` command
```fclip (each | foreach | for-each) [-apFDL] [-c <cmd>] [<base-dir>]```

Performs actions for each path in the clipboard. The actions are performed recursively on contents of
directories with the ‘recursive’ flag (added with `-r`). If a `base-dir` is specified, only files in that
directory are included.

Options:
* `-c <cmd>`, `--exec <cmd>`  
  Execute the given command for each file. All occurences of `{}` in the command are replaced by the path
  to the current file. If no `base-dir` is specified, or if the `-a` option is given, all file paths are
  absolute. Otherwise, they are relative to `base-dir`.
  
  The working directory of the commands will be `base-dir`, or the current working directory if none is
  specified.

* `-p`, `--print`  
  Write all file paths to output. The same rules apply as for `-c`.

* `-a`, `--absolute`  
  Force absolute file paths.

* `-F`, `--files`  
  Only process regular files.

* `-D`, `--dirs`  
  Only process directories.

* `-L`, `--links`  
  Only process symlinks.

Note that the options `-F`, `-D`, `-L` can be combined. For example, `-FD` will include regular files and directories, but not symlinks or other special files.

### `ls` command
```fclip (list | ls) [-a] [<dir>]```

List all files in the directory `<dir>`, indicating the state of each of the files as follows:
* `[+]` – The file is in the clipboard.
* `[*]` – The file is in the clipboard and is marked as ‘recursive’.
* `[^]` – The file is in the clipboard because of one of its parent directories is marked as ‘recursive’.
* `[>]` – The file is a directory that is not in the clipboard, but some of the files under that
  directory are.
* `[ ]` – The file is not in the clipboard.

The `-a` (`--all`) option shows hidden files.

### `help` command
```fclip help [<command>]```

Display help information about a command.

### `rm` command
```fclip (remove | rm) [-r] [<files>...]```

Removes one or more file paths from the clipboard. If no paths are specified as arguments, a list of paths
is expected on the standard input, one file per line.

If the `-r` (`--recursive`) option is given, directories will be removed including their contents. Note that
this option is not necessary for removing directories added with `fclip add -r`.

### `stash` command
```fclip stash [ push | pop [<id>] | drop [<id>] | list | clear ]```

This is a family of commands that manipulate the stack of saved clipboard states (‘stashes’):
* `stash [push]`  
  Stashes away the current state of the clipboard. The state gets pushed onto the top of the stack, becoming
  stash #0. After executing this command, the clipboard will be empty.

* `stash pop [<id>]`  
  Restores the stash with the given number. If no `id` is given, the most recent stash (#0) is restored.

  For this command to succeed, the clipboard must be empty.

* `stash drop [<id>]`  
  Removes the stash with the given number. If no `id` is given, the most recent stash (#0) is removed.

* `stash list`  
  For each of the stashes on the stack, its ID and the path to the directory containing the stashed files
  is displayed.

* `stash clear`  
  Removes all stashes.

### `status` command
```fclip status```

Shows info about the clipboard. If the clipboard contains some files, the path to the directory containing
them is displayed. All stashes are listed as well.