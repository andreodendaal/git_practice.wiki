# Git Resources

[Git in 15 minutes](https://optionalbits.com/learn-git-in-15-minutes-7ca9f91e355c)

## Common Git commands:

* git init
* git commit -m "commit description"
* git remote add origin "git remote url"
* git stage .
* git add .
* git remote set-url origin "git remote url"
* git push -u origin master
* git commit -am 'resolve conflicts' [merge existing files with new files from unrelated pull request]

## Change user
* git config --local credential.helper ""
* git push origin master
# Remove big files from an earlier commit:
ref - https://czettner.com/blog/15/07/16/deleting-big-files-git-history
From an error on a push to the remote:

 `remote: warning: File <path/filename> is 52.24 MB; this is larger than GitHub's recommended maximum file size of 50.00 MB
`

I used [this step](https://stackoverflow.com/a/23657759/6549295) to remove the file. 

`git filter-branch --index-filter 'git rm -r --cached --ignore-unmatch <file/dir>' HEAD`

It worked perfectly.

I then got an error on a second file that I needed to remove: remote: error: File <path/filename> is 109.99 MB; this exceeds GitHub's file size limit of 100.00 MB

I tried the same step, got an error: "A previous backup already exists in <path/filename>"

From research on [this website](https://czettner.com/blog/15/07/16/deleting-big-files-git-history) 

I used the command: 

`git filter-branch --force --index-filter "git rm --cached --ignore-unmatch <path/filename>" --prune-empty --tag-name-filter cat -- --all`

Worked great, and the large files were removed.

Unbelievably, the push still failed with another error: error: RPC failed; curl 56 OpenSSL SSL_read: SSL_ERROR_SYSCALL, errno 104 fatal: The remote end hung up unexpectedly

This I fixed by directly modifying the .git config file - `postBuffer = 999999999` 

After that the push went through!
