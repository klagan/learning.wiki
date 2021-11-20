
## `remote: No anonymous write access. fatal: Authentication failed for '[repo address]`

1. Check SSH access is working

    ```bash
    ssh -T git@github.com  
    ```

2. Set remote origin

    ```bash
    git remote set-url origin git@github.com:USERNAME/REPO.git
    ```

## Add SSH password to keychain

```bash
# ssh-add -K ~/.ssh/id_rsa
ssh-add --apple-use-keychain ~/.ssh/id_rsa  
```

## `Error: The following directories are not writable by your user: /usr/local/share/man/man8`

```bash
sudo chown -R $(whoami) /usr/local/share/man/man8
```

## ssh-add returns with: `Error connecting to agent: No such file or directory`

The `ssh-agent` is not running so we need to set it: `ssh-agent pwsh` workd for me