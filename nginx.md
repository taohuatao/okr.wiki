user  nginx;
worker_processes  1;

error_log  /var/log/nginx/error.log warn;
pid        /var/run/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;
	client_max_body_size 50m; 
	
	##########################【DSM】通讯网关服务#####################################
    upstream dsm_gate_stream{
		server 172.31.57.203:8080 weight=1;
    }
	##########################【DSM】后台##############################################
    upstream dsm_web_stream{
		server 172.31.57.4:8082 weight=1;
    }
	
	##############################【DSM后台】#############################
	server {
        listen       80;
        server_name  dsm.jsclp.cn dsm.gate.jsclp.cn;
		
		location ^~ /dsm/upload {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
            proxy_pass http://dsm_web_stream;
        }
		
        location ^~ /dsm/static/ {
            alias /usr/local/static/dsm/static/;
        }
		
        location ~ /dsm/api {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
			proxy_pass http://dsm_gate_stream;
        }
		
        location ~ /dsm {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
			proxy_pass http://dsm_web_stream;
        }
    }
	
	
	##########################【阳光充电】直流桩通讯网关接口##########################
    upstream sun_dcgate_stream{
        server 127.0.0.1:9020 weight=1;
        server 127.0.0.1:9021 weight=1;
        server 127.0.0.1:9022 weight=1;
    }
	
	##############################【阳光充电】直流桩通讯网关接口####################################
    server {
        listen       9010;
        server_name  a.jsclp.cn;
		
        location ~ /cpm/api/app/sms {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
            proxy_pass http://sun_web_stream;
        }
		
		location ~ /cpm/api/app/version {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
            proxy_pass http://sun_web_stream;
        }
		
		location ~ /cpm/api/app/member/imgChange {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
            proxy_pass http://sun_web_stream;
        }
		
        location ~ /cpm/api {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
            proxy_pass http://sun_dcgate_stream;
        }
    }
	
	##############################【阳光充电】二代机器后台####################################
    upstream sun_web_stream{
        server 172.31.57.4:8081 weight=1;
    }
	##############################【阳光充电】二代机器后台####################################
    server {
        listen       80;
        server_name sun.jsclp.cn;
		client_max_body_size 50m; 
		
        location ^~ /cpm/static/ {
            alias /usr/local/static/cpm/static/;
        }
		
        location / {
            root /usr/local/static/zd/;
        }
		
        location ~ /cpm/upload {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
            proxy_pass http://sun_web_stream;
			client_max_body_size 50m; 
        }
		
        location ~ /cpm/a {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
            proxy_pass http://sun_web_stream;
        }
		
        location ~ /cpm/api {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
            proxy_pass http://sun_web_stream;
        }
		
        location ~ /cpm {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
           proxy_pass http://sun_web_stream;
        }
    }
	
	##########################阳光充电微信公众号########################################
    upstream sz_web_stream{
		server 172.31.57.4:8085 weight=1;
		server 172.31.57.4:8086 weight=1;
    }
	
	##########################阳光充电微信公众号########################################
    server {
        listen       80;
        server_name  sz.jsclp.cn;
		
        location ^~ /cpm/static/ {
             alias /usr/local/static/cpm/static/;
        }
		
        location / {
            root /usr/local/static/zd/;
        }
		
        location ~ /cpm/upload {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
            proxy_pass http://sz_web_stream;
        }
		
        location ~ /cpm {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
           proxy_pass http://sz_web_stream;
        }
    }
	
	##############################【园区平台和连云港平台】####################################
	 upstream sun_web_wx_stream{
        server 172.31.59.2:8082 weight=1;
    }
	upstream sun_web_lygv321_stream{
        server 172.31.59.2:8088 weight=1;
    }
	upstream sun_web_lygv211_stream{
        server 172.31.59.2:8089 weight=1;
    }
	##############################【园区平台和连云港平台】####################################
    server {
        listen       80;
        server_name wx.jsclp.cn;
		client_max_body_size 50m; 
		proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Real-Port $remote_port;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		
		location ~ /cpm/connlygv3/connect/query_station_stats {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
            proxy_pass http://sun_web_lygv211_stream;
        }
		
		location ~ /cpm/connlygv3/connect/query_order_info {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
            proxy_pass http://sun_web_lygv211_stream;
        }
		
		location ~ /cpm/connlygv3 {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
            proxy_pass http://sun_web_lygv321_stream;
        }
		
		location ~ /cpm/conn {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
            proxy_pass http://sun_web_wx_stream;
        }
		
        location ~ /cpm/a {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
            proxy_pass http://sun_web_wx_stream;
        }
		
        location ~ /cpm {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
            proxy_pass http://sun_web_wx_stream;
        }
    }
	
	##############################【官方网站】####################################
    server {
        listen       80;
        server_name www.jsclp.cn;
		client_max_body_size 50m; 
		
        location ^~ /cpm/static/ {
            alias /usr/local/static/cpm/static/;
        }
		
        location / {
            root /usr/local/static/zd/;
        }
		
    }
	
	##############################【手机官方网站】####################################
	server {
		#index index.html index.html;
		listen       80;
		server_name  wap.jsclp.cn;
		client_max_body_size 50m; 
		
		location / {
			root /usr/local/static/wap/zddl/;
		}
	}
	
	##############################【充电监控运营平台V3】后台####################################
    upstream cpmV3_web_stream{
		ip_hash;
        server 172.31.57.4:8085 weight=1;
		server 172.31.57.4:8086 weight=1;
    }
    upstream cpmV3_api_stream{
	    server 127.0.0.1:9023 weight=1;
        server 127.0.0.1:9024 weight=1;
    }
	##############################【充电监控运营平台V3】后台####################################
    server {
        listen       80;
        server_name cpm.jsclp.cn;
		client_max_body_size 50m; 
		
        location ~ /pile/cmd {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
            proxy_pass http://172.31.57.202:8000;
			client_max_body_size 50m; 
        }
		
        location ~ /cpm/upload {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
            proxy_pass http://cpmV3_web_stream;
			client_max_body_size 50m; 
        }
		
		 location ~ /cpm/api {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
			proxy_pass http://cpmV3_api_stream;
        }
		
        location ~ /cpm/a {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
            proxy_pass http://cpmV3_web_stream;
        }

        location ~ /cpm {
			proxy_connect_timeout   3;
			proxy_send_timeout      30;
			proxy_read_timeout      30;
           proxy_pass http://cpmV3_web_stream;
        }
    }
	
	
    #gzip  on;
    #include /etc/nginx/conf.d/*.conf;
}
