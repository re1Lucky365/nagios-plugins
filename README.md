# 1. SSH public key fingerprint
ssh-keygen -lf ~/.ssh/id_ed25519.pub

# 2. GPG signing key ID
gpg --list-secret-keys --keyid-format=long

# 3. Verify local Git bundles and generate SHA-256 manifest
sha256sum *.bundle > BUNDLE_SHA256SUMS.txt
README