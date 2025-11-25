# Flask Application Deployment Guide

This guide provides step-by-step instructions for deploying the Flask web application on a Ubuntu VPS.

## 1. Server Setup and Firewall Configuration

### Update Package Manager and Install Essential Packages

First, update the package manager's cache and install essential packages:

```bash
sudo apt update
sudo apt install python3-pip python3-dev build-essential libssl-dev libffi-dev python3-setuptools nginx
```

### Configure Firewall

Next, configure the firewall to allow web traffic. We will use UFW (Uncomplicated Firewall) for this.

1.  **Allow OpenSSH:**
    ```bash
    sudo ufw allow OpenSSH
    ```

2.  **Allow Nginx:**
    ```bash
    sudo ufw allow 'Nginx Full'
    ```

3.  **Enable the firewall:**
    ```bash
    sudo ufw enable
    ```

When prompted, enter `y` to proceed. You can check the firewall status with `sudo ufw status`.

## 2. Application Code Setup

### Clone the Repository

Clone your Flask application's repository from GitHub (or your preferred version control system). Replace `your_repository_url` with your actual repository URL.

```bash
git clone your_repository_url
cd your_project_directory
```

### Create a Virtual Environment

Create a virtual environment to isolate your application's dependencies.

```bash
sudo apt install python3-venv
python3 -m venv venv
source venv/bin/activate
```

### Install Dependencies

Install the required Python packages using pip. For this application, you need Flask and Gunicorn.

```bash
pip install flask gunicorn
```
**Note:** For a real-world application, it is better to manage dependencies with a `requirements.txt` file. You can create one with `pip freeze > requirements.txt` and install from it using `pip install -r requirements.txt`.

## 3. Gunicorn and systemd Configuration

### Add User to `www-data` Group

Add your user to the `www-data` group to grant Nginx access to the Gunicorn socket.

```bash
sudo usermod -aG www-data your_username
```

### Create a systemd Service File

Create a systemd service file to manage the Gunicorn process. This ensures your application starts automatically and is managed as a service.

Create and open a new service file with a text editor like nano:

```bash
sudo nano /etc/systemd/system/your_project.service
```

Add the following content to the file. Replace `your_project_directory`, `your_username`, and `your_project` with your actual project details.

```ini
[Unit]
Description=Gunicorn instance to serve your_project
After=network.target

[Service]
User=your_username
Group=www-data
WorkingDirectory=/path/to/your_project_directory
Environment="PATH=/path/to/your_project_directory/venv/bin"
ExecStart=/path/to/your_project_directory/venv/bin/gunicorn --workers 3 --bind unix:your_project.sock -m 007 app:app

[Install]
WantedBy=multi-user.target
```

### Start and Enable the Service

Now, start the Gunicorn service and enable it to run on boot:

```bash
sudo systemctl start your_project
sudo systemctl enable your_project
```

You can check the status of the service with:

```bash
sudo systemctl status your_project
```

## 4. Nginx Configuration

### Create an Nginx Server Block

Create a new Nginx server block configuration file.

```bash
sudo nano /etc/nginx/sites-available/your_project
```

Add the following server block configuration. Replace `your_domain` and `your_project` with your actual domain name and project details.

```nginx
server {
    listen 80;
    server_name your_domain www.your_domain;

    location / {
        include proxy_params;
        proxy_pass http://unix:/path/to/your_project_directory/your_project.sock;
    }
}
```

### Enable the Server Block

Link the new server block to the `sites-enabled` directory.

```bash
sudo ln -s /etc/nginx/sites-available/your_project /etc/nginx/sites-enabled
```

### Test and Restart Nginx

Test the Nginx configuration for syntax errors and restart the service.

```bash
sudo nginx -t
sudo systemctl restart nginx
```

Your Flask application should now be accessible from your server's domain name or IP address.

## 5. Secure Your Site with HTTPS

For a production environment, it is crucial to secure your site with HTTPS. You can use Let's Encrypt to obtain a free SSL certificate.

1.  **Install Certbot:**
    ```bash
    sudo apt install certbot python3-certbot-nginx
    ```

2.  **Obtain and Install the Certificate:**
    ```bash
    sudo certbot --nginx -d your_domain -d www.your_domain
    ```

Certbot will automatically update your Nginx configuration to use the SSL certificate.
