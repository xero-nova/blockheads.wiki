## Prerequisites

- Ubuntu 22.04 Server
- Root or sudo access
- Basic knowledge of Linux terminal

## Quick Installation

Run the following command as root or with sudo:

```bash
curl -sSL https://raw.githubusercontent.com/xero-nova/blockheads/main/install-linux.sh | sudo bash
```

## Manual Installation

If you prefer to install manually:

```bash
# Install dependencies
sudo apt-get update
sudo apt-get install libgnustep-base1.28 libdispatch0 patchelf curl -y

# Download and extract
curl -L -o blockheads_server171.tar.gz https://archive.org/download/BHSv171/blockheads_server171.tar.gz
tar xzf blockheads_server171.tar.gz
rm blockheads_server171.tar.gz
chmod +x blockheads_server171

# Patch library dependencies
patchelf --replace-needed libgnustep-base.so.1.24 libgnustep-base.so.1.28 blockheads_server171
patchelf --replace-needed libobjc.so.4.6 libobjc.so.4 blockheads_server171
patchelf --replace-needed libgnutls.so.26 libgnutls.so.30 blockheads_server171
patchelf --replace-needed libgcrypt.so.11 libgcrypt.so.20 blockheads_server171
patchelf --replace-needed libffi.so.6 libffi.so.8 blockheads_server171
patchelf --replace-needed libicui18n.so.48 libicui18n.so.70 blockheads_server171
patchelf --replace-needed libicuuc.so.48 libicuuc.so.70 blockheads_server171
patchelf --replace-needed libicudata.so.48 libicudata.so.70 blockheads_server171
patchelf --replace-needed libdispatch.so libdispatch.so.0 blockheads_server171
```