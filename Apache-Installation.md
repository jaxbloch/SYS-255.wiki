Installing the Apache HTTP server on Linux involves the following steps:

Keep in mind that on Red Hat-based Linux distributions, Apache runs under the service name httpd.

1. Update and install Apache: sudo dnf install httpd -y
2. Start and enable the service: sudo systemctl enable --now httpd
3. While not required, consider configuring your firewall to open the ports for HTTP/HTTPS: 
sudo firewall-cmd --permanent --add-service={http,https}
sudo firewall-cmd --reload

To verify the successful installation, open a web browser on a Windows workstation and navigate to http://localhost. If you see the default Apache welcome page, the installation was successful.