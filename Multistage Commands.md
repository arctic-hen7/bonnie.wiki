A simple, but very useful feature of Bonnie is multistage commands, which allow you to run multiple commands in series.

```toml
version = "0.3.0"

[scripts]
test = [
	"echo 1",
	"echo 2",
	"echo 3"
]
```

```
bonnie test	# 1
		# 2
		# 3
```

That example mostly speaks for itself. Wherever you can define a traditional string command, you can define that command as an array of commands instead if you want.

Note crucially that multistage commands will be executed in series, and only if the preceding commands succeed! If one of them fails (returns a non-zero exit code), the remaining commands will not be run! To change this behavior, you'll need to use *ordered subcommands*, which are a much more complex feature that you can read more about [here](./Getting-Started-with-Bones).

**WARNING:** Multistage commands currently run each stage in a different shell, which would be equivalent to opening a new terminal for each new command (`cd` doesn't work as expected in the following stages for example). This has been brought up in #17 and a fix is underway and will be released shortly.
