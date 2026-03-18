# Overview

## Deliverable 1: Fw01 Configurations
<img width="715" height="392" alt="image" src="https://github.com/user-attachments/assets/0a5800aa-27c2-497f-9df6-06fb6e772fb3" />

<img width="710" height="386" alt="image" src="https://github.com/user-attachments/assets/2b5b8958-e70c-4b26-ba49-1b50658a59e0" />

<img width="716" height="388" alt="image" src="https://github.com/user-attachments/assets/f40d548b-7ba5-4788-84b9-170743c62a6c" />

<img width="559" height="393" alt="image" src="https://github.com/user-attachments/assets/2123f9f6-1ac6-46c1-a955-662aa0bae302" />

<img width="514" height="386" alt="image" src="https://github.com/user-attachments/assets/9f126277-22c5-4bf0-a53a-6e6245faf066" />

<img width="720" height="385" alt="image" src="https://github.com/user-attachments/assets/4efdbc71-3a4a-4ca6-9789-4fe8ea3c3cec" />

<img width="485" height="68" alt="image" src="https://github.com/user-attachments/assets/a59b91ef-0ba9-4846-9bf6-c49014f592ca" />

## Deliverable 2: Setting Up a Nginx Web Server on Linux
The following steps will cover setting up and configuring a Nginx web server on a Linux system. The first thing that needs to be done is an update to make sure all of the most recent packages are available. Once that is done then install nginx.

```
sudo apt update
sudo apt install nginx
```

After installing the service needs to be started and enabled to start on boot. This is done with the following:

```
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx #to check if it started properly
```

Once it is installed and running the firewall rules on the system need to be changed to allow HTTP and HTTPS traffic. This can be done using the following commands:

```
sudo ufw app list #to check the firewall profiles
sudo ufw allow 'Nginx Full' #allows both HTTP and HTTPS traffic
sudo ufw status #to check the firewall status
```

To create your own site with nginx the following needs to be done:

1. Create the websites root directory

``` sudo mkdir -p /var/www/mysite/html ```

2. Set the correct permissions

```
sudo chown -R $user:$user /var/www/mysite/html
sudo chomd -R 755 /var/www/mysite
```

3. Create the Site

``` nano /var/www/mysite/html/index.html ```

4. Create a Nginx server block

```
sudo nano /etc/nginx/sites-available/mysite
```

File should be configured along the lines of:

```
server {
   listen 80;
   server_name domain_name_or_ip_address;
   
   root /var/www/mysite/html;
   index index.html;

   location / {
       try_files $uri $uri/ =404;
   }
}
```

5. Enable the site by symlinking it 

```
sudo ln -s /etc/nginx/sites-available/mysite /etc/nginx/sites-enabled/
```

6. Test your configuration for errors

```
sudo nginx -t
```

7. Reload Nginx

```
sudo systemctl reload nginx
```



## Deliverable 3: Creating key pair using PowerShell/Sharing key with Linux system

### Creating SHH Key pair

To create a ssh key pair in Powershell use the following command:

``` powershell
ssh-keygen -t ed25519 -C "Comment" 
```

- You will then be prompted to choose a save location press enter to accept the default
- You will then be prompted to set a passphrase, press enter for no passphrase. 

### Sharing Key to Linux System

To share the public key with a linux system use the following command:

``` powershell
ssh-copy-id user@linux-host
```

