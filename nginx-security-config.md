# Hide Nginx Server Header - Security Configuration

## Problem
The nginx server header reveals version information (`Server: nginx/1.29.1`) which can help attackers identify potential vulnerabilities.

## Solutions

### Method 1: Using server_tokens directive (Recommended)

Add this to your nginx configuration file (usually `/etc/nginx/nginx.conf` or in your site-specific config):

```nginx
# In the http block
http {
    # Hide nginx version in error pages and Server header
    server_tokens off;
    
    # Your other configurations...
}
```

### Method 2: Complete Server Header Removal (More Secure)

If you want to completely remove the Server header, you'll need the `headers-more-nginx-module`. First install it:

```bash
# On Ubuntu/Debian
sudo apt-get install nginx-module-headers-more

# On CentOS/RHEL
sudo yum install nginx-module-headers-more
```

Then add to your nginx configuration:

```nginx
# Load the module (at the top of nginx.conf)
load_module modules/ngx_http_headers_more_filter_module.so;

http {
    # Hide nginx version
    server_tokens off;
    
    # Completely remove Server header
    more_clear_headers Server;
    
    # Your other configurations...
}
```

### Method 3: Custom Server Header

If you want to set a custom server header instead:

```nginx
http {
    server_tokens off;
    more_set_headers "Server: MyCustomServer";
}
```

### Method 4: Docker/Docker-compose Configuration

If you're using Docker, create an nginx configuration file:

**nginx.conf:**
```nginx
events {
    worker_connections 1024;
}

http {
    server_tokens off;
    
    upstream app {
        server app:3001;
    }
    
    server {
        listen 80;
        
        location / {
            proxy_pass http://app;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

## Implementation Steps

1. **Locate your nginx configuration file:**
   ```bash
   # Common locations:
   /etc/nginx/nginx.conf
   /etc/nginx/sites-available/default
   /etc/nginx/sites-enabled/default
   ```

2. **Edit the configuration:**
   ```bash
   sudo nano /etc/nginx/nginx.conf
   ```

3. **Add the security directive:**
   Add `server_tokens off;` in the `http` block.

4. **Test the configuration:**
   ```bash
   sudo nginx -t
   ```

5. **Reload nginx:**
   ```bash
   sudo systemctl reload nginx
   # or
   sudo service nginx reload
   ```

6. **Verify the change:**
   ```bash
   curl -I http://your-domain.com
   ```

## Testing

After implementing the changes, test with:

```bash
# Check response headers
curl -I http://your-domain.com

# Or use browser developer tools
# Network tab -> Check response headers
```

You should no longer see the nginx version in the Server header.

## Additional Security Headers

Consider adding these security headers as well:

```nginx
http {
    server_tokens off;
    
    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Content-Security-Policy "default-src 'self'" always;
}
```

## Note for Your Application

Since your application is a Twilio Webchat Widget running on Express.js (port 3001), nginx is likely configured as a reverse proxy in your production environment. Apply these changes to your production nginx configuration.