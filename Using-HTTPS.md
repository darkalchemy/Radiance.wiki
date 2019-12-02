Radiance does not currently support https connections. So, to maintain the security of your users and your site, you will need to set up and additional nginx server block as a reverse proxy. Then the users torrent client connects to nginx and nginx forwards the traffic to Radiance.

This is what I am using.
```
server {
    root /var/www/master/public/;

    index index.php;

    server_name pu-239.pw;

    access_log off;
    error_log off;                       

    location / {
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_pass http://localhost:34345; # Port Radiance is listening on
    }

    listen [::]:33333 ssl ipv6only=on; # Port client connects to
    listen 33333 ssl; # Port client connects to
    ssl_certificate /etc/letsencrypt/live/pu-239.pw/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/pu-239.pw/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
}
```
