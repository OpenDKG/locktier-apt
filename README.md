# OpenDKG LockTier APT Repository

Official signed Debian/Ubuntu APT repository for OpenDKG/LockTier.

## Quick Install

    curl -fsSL https://opendkg.github.io/locktier-apt/locktier-apt.gpg | sudo gpg --dearmor -o /usr/share/keyrings/locktier-apt.gpg
    echo "deb [arch=amd64 signed-by=/usr/share/keyrings/locktier-apt.gpg] https://opendkg.github.io/locktier-apt stable main" | sudo tee /etc/apt/sources.list.d/locktier.list
    sudo apt-get update && sudo apt-get install -y locktier-firewall
