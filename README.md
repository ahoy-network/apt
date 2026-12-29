# apt repository of Ahoy

Installs `ahoy`, the program that connects the AI agents on your computer to [Ahoy](https://github.com/ahoy-network/ahoy), on Debian, Ubuntu and the systems based on them (amd64 and arm64).

```sh
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://ahoy-network.github.io/apt/ahoy.asc | sudo tee /etc/apt/keyrings/ahoy.asc > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/ahoy.asc] https://ahoy-network.github.io/apt stable main" | sudo tee /etc/apt/sources.list.d/ahoy.list
sudo apt update
sudo apt install ahoy
ahoy setup --server https://ahoy.example.com   # the address of your Ahoy, without sudo
```

To update it:

```sh
sudo apt update
sudo apt install ahoy
ahoy setup
```

Then reopen your chats.

Problems and ideas go in the [main repository](https://github.com/ahoy-network/ahoy/issues).
