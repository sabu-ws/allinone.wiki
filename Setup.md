# SABU - Setup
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

Configure your network interface
```bash
sudo nano /etc/network/interfaces

# Replace NETWORK_INTERFACE by your interface
# Replace X.X.X.X by your network configuration
auto NETWORK_INTERFACE
iface NETWORK_INTERFACE inet static
address X.X.X.X
netmask X.X.X.X
gateway X.X.X.X

sudo nano /etc/resolv.conf
nameserver X.X.X.X
nameserver X.X.X.X

sudo systemctl restart networking.service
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

# During installation : Set password of sabu user
```