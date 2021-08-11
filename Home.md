# Obsidian-Git documentation
- [[Installation]]
- [[Common issues]]
- [[Tips and Tricks]]

## Requirements
- initialized git repository
- credentials are set up
- remote repository
- upstream/tracking branch (run `git push`. Git should prompt you a command)
- at least one pushed commit

[How to create a local repo and push it to GitHub](https://docs.github.com/en/github/importing-your-projects-to-github/adding-an-existing-project-to-github-using-the-command-line)

## SSH-Authentication
> This is a typical example of a trade-off between security and convenience. [...] The most appropriate solution depends on the usage scenario and desired level of security.

If you want to use SSH and have a passphrase for your ssh-key, you have to add it to the ssh-agent so that Obsidian can access it. Read more at this [summary](https://unix.stackexchange.com/questions/90853/how-can-i-run-ssh-add-automatically-without-a-password-prompt/90869#90869) to start `ssh-agent` on system startup.