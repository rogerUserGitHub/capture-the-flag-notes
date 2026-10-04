# Key Commands for SSH

## SSH

```bash
# Basic connection (default port 22)
ssh mark@10.112.171.131

# Connect on a non-standard port (-p specifies port)
ssh -p 2222 mark@10.112.171.131

# Use a specific private key (-i = identity file)
# Useful when the server uses key-based auth instead of a password
ssh -i ~/.ssh/custom_key mark@10.112.171.131

# Jump through a bastion/jump host to reach an internal server
# Bastion = a publicly accessible host used as a gateway to internal network
ssh -J bastion.example.com mark@internal-server

# Local port forwarding: forwards a port on YOUR machine to a port on the remote machine
# Here: localhost:8080 → remote:80  (useful to access a web server behind a firewall)
ssh -L 8080:localhost:80 mark@10.112.171.131
# Then browse to http://localhost:8080 on your machine

# Dynamic port forwarding: turns SSH into a SOCKS5 proxy
# Route traffic through the remote host (useful with proxychains for pivoting)
ssh -D 9050 mark@10.112.171.131
# Pair with: proxychains nmap ... or configure browser to use SOCKS5 127.0.0.1:9050

# Run a single command without an interactive shell
# Great for quick enumeration
ssh mark@10.112.171.131 "cat /etc/passwd"
ssh mark@10.112.171.131 "id; whoami; hostname"

# Verbose mode: useful for debugging connection issues
ssh -v mark@10.112.171.131   # -vv or -vvv for even more detail

# Disable strict host key checking (useful in labs, never in production)
ssh -o StrictHostKeyChecking=no mark@10.112.171.131
```

## Secure File Transfer Protocol (SFTP)

```bash
# Connect to remote host
sftp mark@10.112.171.131

# Connect on a non-standard port
sftp -P 2222 mark@10.112.171.131   # Note: capital -P, unlike ssh's lowercase -p

# Once inside the SFTP shell:
ls                        # list remote directory
lls                       # list LOCAL directory (l prefix = local)
pwd                       # remote working directory
lpwd                      # local working directory
cd /home/mark             # change remote directory
lcd ~/Downloads           # change local directory
get remotefile.txt        # download file to local machine
get -r remotefolder/      # download entire folder recursively
put localfile.txt         # upload file to remote machine
put -r localfolder/       # upload entire folder
mkdir newfolder           # make directory on remote
rm remotefile.txt         # delete remote file
exit                      # quit SFTP
```

## Secure Copy Protocol (SCP)

```bash
# Copy file FROM remote TO local
scp mark@10.112.171.131:/home/mark/archive.tar.gz ~/

# Copy file FROM local TO remote
scp backup.tar.bz2 mark@10.112.171.131:/home/mark/

# Copy an entire directory recursively (-r)
scp -r mark@10.112.171.131:/home/mark/docs/ ~/loot/

# Use a non-standard port (-P, capital P like SFTP)
scp -P 2222 mark@10.112.171.131:/etc/passwd ~/passwd.txt

# Use a specific private key
scp -i ~/.ssh/custom_key mark@10.112.171.131:/home/mark/flag.txt ~/
```