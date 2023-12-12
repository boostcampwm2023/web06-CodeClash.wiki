# 기본 준비
설정하기 전에 우선 도메인을 발급받을 필요가 있다. 프로젝트에선 `[codeclash.site](http://codeclash.site)` 도메인을 사용했다.

도메인을 준비했다면 서버에 우선 nginx를 설치한다.

```bash
sudo apt install nginx
sudo service nginx start
```

설치를 하고 실행을 해준다.

# certbot 설치 및 설정

그 다음은 snapd를 이용해서 ssl 인증서 발급, 갱신을 해주는 certbot을 설치했다. 

<img width="541" alt="1" src="https://github.com/boostcampwm2023/web06-CodeClash/assets/111179843/805746cf-fcb4-477c-82ac-fd6c9322d7f6">

certbot을 설치한 뒤 `sudo certbot —nginx` 를 입력하고 이메일, 도메인 이름 등을 안내대로 입력해준다.<br><br>

<img width="726" alt="2" src="https://github.com/boostcampwm2023/web06-CodeClash/assets/111179843/7d1f0542-e5c9-4d90-8935-e400a4bd0d8d">

nginx와 연동해서 자동으로 설정까지 해준다. 마지막으로 nginx 설정 파일을 조금만 수정해주면 완료된다.

# nginx 파일 수정

`/etc/nginx/conf.d/default.conf` 파일을 열어보자. 기본적으로 certbot이 설정해준 내용들이 있을텐데 필요한 부분만 비교하면서 살펴보겠다.

```bash
server {
    listen 80;
    server_name codeclash.site;
    return 301 https://codeclash.site;
}
```

80 포트로 들어오는 http 요청을 443 포트로 리다이렉트 시켜주는 부분이다.

<br>

```bash
server {
    listen 443;
    ssl    on;
    server_name codeclash.site;

    ssl_certificate     /etc/letsencrypt/live/codeclash.site/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/codeclash.site/privkey.pem;

    location / {
      root    /home/codeclash/frontend/build;
      index   index.html;
      try_files $uri $uri/ /index.html;
    }

		location /api {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

        proxy_buffer_size               128k;
        proxy_buffers                   4 256k;
        proxy_busy_buffers_size         256k;

        fastcgi_buffering               on;
        fastcgi_buffer_size             16k;
        fastcgi_buffers                 16 16k;

        proxy_connect_timeout 300s;
        proxy_read_timeout 600s;
        proxy_send_timeout 600s;
    }
}
```

443 포트로 들어오는 요청을 처리하는 부분이다. `location` 윗 부분은 ssl 인증서에 관한 내용인데 기본적으로 설정되어 있고, 아래 부분을 살펴보자.<br><br>

```bash
location / {
      root    /home/codeclash/frontend/build;
      index   index.html;
      try_files $uri $uri/ /index.html;
    }
```

루트 경로(/)로 들어오는 요청에 대한 처리 부분이다. `root` 에서 파일을 찾을 경로를 설정해준다. `index` 에선 기본으로 응답할 파일 이름을 설정해준다. `try_files` 는 요청한 디렉토리, 파일의 존재 여부를 확인하고 존재하지 않으면 `index.html` 을 응답한다.<br><br>

```bash
location /api {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

        proxy_buffer_size               128k;
        proxy_buffers                   4 256k;
        proxy_busy_buffers_size         256k;

        fastcgi_buffering               on;
        fastcgi_buffer_size             16k;
        fastcgi_buffers                 16 16k;

        proxy_connect_timeout 300s;
        proxy_read_timeout 600s;
        proxy_send_timeout 600s;
    }
```

WAS에 보낼 요청의 uri는 `/api/...` 로 시작하게 했는데, 위처럼 리버스 프록싱을 해주기 위해서다.

nginx와 WAS를 같은 서버 인스턴스에서 구동하고 있고, WAS는 3000 포트를 사용하고 있다. 그래서 nginx에서 3000 포트로 리다이렉트만 시켜주면 WAS로 요청이 전달된다.

`proxy_pass` 는 프록싱을 해줄 주소이다. 나머지 설정들은 헤더 설정, 버퍼링 데이터 크기, 연결 타임아웃에 관한 것들인데 기본적으로 설정돼 있어서 따로 수정하진 않았다.