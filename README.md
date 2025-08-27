# yarn-install


# 1. 更新软件包
sudo apt update && sudo apt upgrade -y

# 2. 安装依赖
sudo apt install curl gnupg -y

# 3. 添加 Yarn GPG Key 和软件源
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list

# 4. 安装 Yarn
sudo apt update && sudo apt install yarn -y

# 5. 验证安装
yarn -v
