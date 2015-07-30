* rkt enter

* run rkt nginx

sudo rkt run \
--insecure-skip-verify \
https://github.com/sbatschelet/SpaceCamp/blob/dev/aci/hexfusion-jessie-nginx-latest.aci?raw=true \
--volume volume-var-log-nginx,kind=host,source=/var/log/nginx \
--volume volume-var-www-html,kind=host,source=/var/www/html \
--volume volume-etc-nginx-conf-d,kind=host,source=/etc/nginx/conf.d \
--volume volume-etc-nginx-sites-enabled,kind=host,source=/etc/nginx/sites-enabled \
--volume volume-etc-nginx-certs,kind=host,source=/etc/nginx/certs \
