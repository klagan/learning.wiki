
## `remote: No anonymous write access. fatal: Authentication failed for '[repo address]`

1. Check SSH access is working

    ```bash
    ssh -T git@github.com  
    ```

2. Set remote origin

    ```bash
    git remote set-url origin git@github.com:USERNAME/REPO.git
    ```
