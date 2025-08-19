### **Step 1: System Preparation**
1. **Update system packages and install basic tools:**
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install -y build-essential libyaml-dev vim git dnsutils wget curl unzip neofetch
   ```

2. **Configure unattended-upgrades:**
   ```bash
   sudo apt-get install -y unattended-upgrades
   echo "unattended-upgrades unattended-upgrades/enable_auto_updates boolean true" | sudo debconf-set-selections
   sudo dpkg-reconfigure -plow unattended-upgrades
   ```

---

### **Step 2: Install Web Directory Brute Tools**
```bash
sudo apt install -y gobuster feroxbuster dirsearch
```

---

### **Step 3: Install Cloud Testing Tools**
```bash
sudo apt install -y nuclei s3scanner
```

---

### **Step 4: Install Python and Create Virtual Environment**
1. **Install Python and dependencies:**
   ```bash
   sudo apt install -y python3 python3.11-venv python3-pip
   ```

### **Step 5: Install Google Chrome**
```bash
cd ~/Downloads
wget -q https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install -y ./google-chrome-stable_current_amd64.deb
google-chrome --version
```

---

### **Step 6: Install Ruby and Gems**
```bash
sudo apt install -y ruby ruby-dev libopenssl-ruby
sudo gem install bundler bson bson_ext mongo rchardet
```

---

### **Step 7: Install WPScan**
```bash
sudo gem install wpscan
wpscan --version
```

---

### **Step 8: Install CMSeeK**
```bash
cd ~/Downloads
git clone https://github.com/Tuhinshubhra/CMSeeK
cp -r /home/$USER/Downloads/CMSeeK /opt
cd /opt/CMSeeK
python3 -m venv venv
source /opt/CMSeeK/venv/bin/activate && /opt/CMSeeK/venv/bin/pip install -r requirements.txt
touch cmseek
echo "#!/usr/bin/env /opt/CMSeeK/venv/bin/python" > cmseek
tail -n +2 >> cmseek
chmod +x /opt/CMSeeK/cmseek
ln -s /opt/CMSeeK/cmseek /usr/local/bin/cmseek
```

---

### **Step 9: Install AWS CLI**
```bash
cd ~/Downloads
curl "https://s3.amazonaws.com/aws-cli/awscli-bundle.zip" -o "awscli-bundle.zip"
unzip awscli-bundle.zip
sudo ./awscli-bundle/install -i /usr/local/aws -b /usr/local/bin/aws
aws --version
```

---

### **Step 10: Install SubEnum**
```bash
cd ~/Downloads
git clone https://github.com/bing0o/SubEnum.git
cp -r /home/$USER/Downloads/SubEnum /opt
cd /opt/SubEnum
python3 -m venv venv
source /opt/SubEnum/venv/bin/activate && /opt/SubEnum/venv/bin/pip install -r requirements.txt
touch subenum
echo "#!/usr/bin/env /opt/SubEnum/venv/bin/python" > subenum
tail -n +2 >> subenum
chmod +x /opt/SubEnum/subenum
ln -s /opt/SubEnum/subenum /usr/local/bin/subenum
```

---

### **Step 11: Install WhatWeb**
```bash
cd ~/Downloads
git clone https://github.com/urbanadventurer/WhatWeb.git
cd WhatWeb
sudo make install
```

---

### **Step 12: Install Wappalyzer CLI**
```bash
cd ~/Downloads
git clone https://github.com/gokulapap/wappalyzer-cli
cp -r /home/$USER/Downloads/wappalyzer-cli /opt
cd /opt/wappalyzer-cli
python3 -m venv venv
source /opt/wappalyzer-cli/venv/bin/activate && /opt/wappalyzer-cli/venv/bin/pip install -r requirements.txt
touch wappy
echo "#!/usr/bin/env /opt/wappalyzer-cli/venv/bin/python" > wappy
tail -n +2 /opt/wappalyzer-cli/src/wappy.sh >> /opt/wappalyzer-cli/wappy
chmod +x /opt/wappalyzer/wappy
ln -s /opt/wappalyzer/wappy /usr/local/bin/wappy
```

---

### *** Step 13: Install feroxbuster
```bash
cd ~/Downloads
curl -sL https://raw.githubusercontent.com/epi052/feroxbuster/main/install-nix.sh
mkdir -p /opt/feroxbuster
cp ./install-nix.sh /opt/feroxbuster/install.sh
sudo bash -s $HOME/.local/bin
sudo chmod +x /opt/feroxbuster/feroxbuster
sudo ln -s /opt/feroxbuster/feroxbuster /usr/local/bin/feroxbuster
```

### **Step 13: Verify All Installations**
```bash
# Check installed tools
which gobuster feroxbuster dirsearch nuclei s3scanner wpscan cmseek aws subenum whatweb wappy
```

---

### **Summary**
- All tools are installed in `/usr/local/bin/` or as Python scripts in associated virtual environment and repo in /opt.
- Each python virtual environnements are specific located in each repo in /opt.
