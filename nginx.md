user  nginx;
worker_processes  1;

error_log  /usr/local/nginx/logs/error.log warn;
pid        /usr/local/nginx/logs/nginx.pid;

events {
    worker_connections  1024;
}


http {
    include       mime.types;
    default_type  application/octet-stream;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /usr/local/nginx/logs/access.log  main;

    sendfile        on;
    keepalive_timeout  65;
    client_max_body_size 50m; 

    ##########################APP支付接口########################################
    upstream app_pay_api_stream{
		   server localhost:8085 weight=1;
		   server localhost:8086 weight=1;
    }
	  ##########################APP支付接口########################################
	  
	  ##########################APP支付后台网站########################################
    upstream app_pay_web_stream{
		   server localhost:8088 weight=1;
    }
	  ##########################APP支付后台网站########################################

   server {
        listen       80;
        server_name  localhost;
        large_client_header_buffers 4 16k;
        client_max_body_size 50m; 
        client_body_buffer_size 128k;
        proxy_buffer_size 64k;
        proxy_buffers   4 32k;
        proxy_busy_buffers_size 64k;
        proxy_temp_file_write_size 64k;
        
        location ^~ /appPay/static/ {
             alias /usr/local/static/app-pay/static/;
        }
		
		    location ~ /appPay/api {
			      proxy_connect_timeout   30;
			      proxy_send_timeout      300;
			      proxy_read_timeout      300;
			      proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_pass http://app_pay_api_stream;
        }
		
        location ~ /appPay/a {
			      proxy_connect_timeout   30;
			      proxy_send_timeout      300;
			      proxy_read_timeout      300;
			      proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
			      proxy_pass http://app_pay_web_stream;
        }
        
        location ~ /appPay {
			      proxy_connect_timeout   30;
			      proxy_send_timeout      300;
			      proxy_read_timeout      300;
			      proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
			      proxy_pass http://app_pay_web_stream;
        }
    }

    # another virtual host using mix of IP-, name-, and port-based configuration
    #
    #server {
    #    listen       8000;
    #    listen       somename:8080;
    #    server_name  somename  alias  another.alias;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}


    # HTTPS server
    #
    #server {
    #    listen       443 ssl;
    #    server_name  localhost;

    #    ssl_certificate      cert.pem;
    #    ssl_certificate_key  cert.key;

    #    ssl_session_cache    shared:SSL:1m;
    #    ssl_session_timeout  5m;

    #    ssl_ciphers  HIGH:!aNULL:!MD5;
    #    ssl_prefer_server_ciphers  on;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}

}
