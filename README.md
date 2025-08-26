this is an empty repo which has a valid ssh-ed25519-sk signature

# local verification

first set the allowed_signers file
```
git config gpg.ssh.allowedSignersFile "$(pwd)/allowed_signers"
```

then show the signature
```
git show --show-signature
```
