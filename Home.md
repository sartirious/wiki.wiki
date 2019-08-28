[Windows Subsystem Linux (Ubuntu)](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

Setup
Installing Python
All Python should be done with virtualenvs. Both Python2 and Python3 are acceptable, though Python3 is preferable. You should set up your Python installations on WSL:

sudo apt-get update
sudo apt-get install -y python python-dev python-pip python-virtualenv
sudo apt-get install -y python3 python3-dev python3-pip python3-venv
To avoid installing JupyterLab in every virtual env, I recommend installing it once in your base Python 3 installation and adding virtualenv kernels to it.

sudo pip3 install jupyterlab
Creating a virtual environment and adding to JupyterLab:

python3 -m venv venv
# virtualenv venv
source venv/bin/activate
pip install ipykernel
ipython kernel install --name=<name>

Now, run JupyterLab and create a Notebook with your venv as the kernel!

Setting up AWS CLI + S3 access on WSL
First install AWS CLI:

sudo pip install awscli
Next, set up your credentials file in ~/.aws/credentials:

[default]
aws_access_key_id = ...
aws_secret_access_key = ...
Test:

aws s3 ls s3://mobe-analytics/
Setting up Docker on WSL:
Source: Setting Up Docker for Windows and WSL to Work Flawlessly — Nick Janetakis

Steps:

In Docker settings, check "Expose daemon in tcp://localhost:2375" under "General" and "C" under "Shared Drives"
Run the following commands to install docker-ceon WSL:
# Update the apt package index.
sudo apt-get update

# Install packages to allow apt to use a repository over HTTPS.
sudo apt-get install -y \
   apt-transport-https \
   ca-certificates \
   curl \
   software-properties-common

# Add Docker's official GPG key.
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# Verify the fingerprint.
sudo apt-key fingerprint 0EBFCD88

# Pick the release channel.
sudo add-apt-repository \
  "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) \
  stable"

# Update the apt package index.
sudo apt-get update

# Install the latest version of Docker CE.
sudo apt-get install -y docker-ce

# Allow your user to access the Docker CLI without needing root.
sudo usermod -aG docker $USER
Run sudo mkdir /c and then add the following to ~/.bashrc. This will ensure that volume mounts work correctly.
export DOCKER_HOST=localhost:2375
sudo mount --bind /mnt/c /c
Finally, run sudo visudo and add <you> ALL=(root) NOPASSWD: /bin/mount to the bottom, replacing with your Unix username (echo $USER). This will allow you to run the mount command without supplying a password.
NOTE: When you update your Windows password (every ~90 days), you will need to re-enable your "C" drive (see #1) for volume mounts!