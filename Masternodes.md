## Masternodes

### How do I install a key pair to use with my VPS?

Windows:
> Check out [this guide](https://www.ssh.com/ssh/putty/windows/puttygen).

Linux/Mac:
> * In the terminal type: "ssh-keygen -t rsa -b 4096 -f ~/.ssh/myvps" (from your computer)
> * Follow prompts (I suggest adding a password when prompted)
> * Then to load the key to the server type: "ssh-copy-id ~/.ssh/myvps user@host"
>                             (Obviously replace user with username and host with your VPS IP or domain name)
>  
