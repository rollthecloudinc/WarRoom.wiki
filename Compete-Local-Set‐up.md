* Chrome
* Docker Desktop
* VSCode
* AWS cli
  * requires intervention by admin to create new IAM user and manage permissions.
* NVM (node version manager)
  * mac: requires XCode install
  * install node 18 (latest)
    * nvm install 18
    * make 18 default: nvm alist default 18

# Github

Creating an SSH key for GitHub involves generating a new SSH key, adding it to the ssh-agent, and adding it to your GitHub account. Here's how you can do it:

Open Terminal.

Paste the following text, substituting in your GitHub email address:

ssh-keygen -t ed25519 -C "your_email@example.com"
If you are using an older version of the OpenSSH that does not support ed25519, you can use rsa:

ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
When you're prompted to "Enter a file in which to save the key," press Enter. This accepts the default file location.

At the prompt, type a secure passphrase. Leave it empty for no passphrase.

Add your SSH key to the ssh-agent. If you are using macOS Sierra 10.12.2 or later, you will need to modify your ~/.ssh/config file to automatically load keys into the ssh-agent and store passphrases in your keychain.

eval "$(ssh-agent -s)"
If you're using macOS, you'll need to modify your ~/.ssh/config file to automatically load keys into the ssh-agent and store passphrases in your keychain.
touch ~/.ssh/config
open ~/.ssh/config
This will open the file in your default text editor. Add the following lines to it:

Host *
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
Add your SSH private key to the ssh-agent:
ssh-add -K ~/.ssh/id_ed25519
Copy the SSH key to your clipboard. If you have xclip installed, use:
xclip -selection clipboard < ~/.ssh/id_ed25519.pub
If xclip is not installed and you don't want to install it, you can load the key into memory with cat:

cat ~/.ssh/id_ed25519.pub
Then manually select the key to copy it.

Add the copied key to GitHub:

In the upper-right corner of any page on GitHub, click your profile photo, then click Settings.
In the user settings sidebar, click SSH and GPG keys.
Click New SSH key.
In the "Title" field, add a descriptive label for the new key. For example, if you're using a personal Mac, you might call this key "Personal MacBook Air".
Paste your key into the "Key" field.
Click Add SSH key.
Confirm the action by entering your GitHub password.

Now you should be able to push to GitHub repositories using SSH authentication.