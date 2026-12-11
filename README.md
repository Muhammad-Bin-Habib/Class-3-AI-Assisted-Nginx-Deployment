# Class 3 – AI-Assisted Application Deployment Using Nginx

## Project Overview
This assignment demonstrates hosting an existing web application on an AWS EC2 Ubuntu instance using Nginx.

## Technologies Used
- AWS EC2
- Ubuntu Linux
- Nginx
- HTML
- CSS
- JavaScript

## LinkedIn Link
https://lnkd.in/p/d2BteDvz

## Deployment Environment
- **Cloud Platform:** AWS
- **Instance OS:** Ubuntu
- **Web Server:** Nginx
- **Web Root:** `/var/www/html/`

## Verification

The Nginx service was verified using:

```bash
sudo systemctl status nginx
```

The deployed application files were checked using:

```bash
ls -lah /var/www/html/
```

The local server response was tested using:

```bash
curl -I http://localhost
```

**Result:** HTTP 200 OK — Nginx successfully served the application.

## Application Access

The deployed website was accessed through the EC2 instance's Public IPv4 address in a web browser.

## Screenshots

The `screenshots/` directory contains evidence of:
- Nginx service running.
- Application files in the web root.
- Successful HTTP response.
- Application running in the browser.

## Conclusion

Successfully verified and accessed the existing web application hosted on an AWS EC2 Ubuntu instance using Nginx.
