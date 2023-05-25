# SABU - Setup
Before setup, read the [requirements](https://github.com/SABU-WS/SABU/wiki/Requirements)

## 🔧 How to install
Prepare your environnement
```bash
# Update
sudo apt update

# Install git
sudo apt install git -y
```

Configure your network interface
```
sudo nano /etc/network/interfaces

# The primary network interface
auto NETWORK_INTERFACE
iface NETWORK_INTERFACE inet static
address X.X.X.X
netmask X.X.X.X
gateway X.X.X.X
```

Start SABU Installation
```bash
# Clone the repositorie
git clone https://github.com/SABU-BSI/SABU.git
cd SABU

# Run the installation script
./setup.sh
```