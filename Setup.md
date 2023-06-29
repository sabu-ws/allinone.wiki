# 🔧 SABU - Setup
Before setup, read the [requirements](https://github.com/SABU-WS/SABU/wiki/Requirements)

## How to install
Prepare your environnement
```bash
# Update & Upgrade
sudo apt update
sudo apt upgrade -y

# Install git
sudo apt install git -y
```

Start SABU Installation
```bash
# Clone the repositorie
git clone https://github.com/SABU-WS/SABU.git
cd SABU
chmod +x ./setup.sh

# Run the installation script
# Please use root user
./setup.sh
```