### Ubuntu

sudo apt-get install php5-imagick

sudo apt-get install python-xlrd

sudo apt-get install python-xlwt

sudo apt-get install python-textile

/etc/supervisor/conf.d/celeryd.conf

<pre>
; ==============================================
;  celery worker supervisor for Django
; ==============================================

[program:celery]
command=python /opt/www/scanadmin/manage.py celery worker --loglevel=INFO
directory=/opt/www/scanadmin/
user=www-data
numprocs=1
stdout_logfile=/var/log/celeryd.log
stderr_logfile=/var/log/celeryd.log
autostart=true
autorestart=true
startsecs=10

; Need to wait for currently executing tasks to finish at shutdown.
; Increase this if you have very long running tasks.
stopwaitsecs = 600

; if rabbitmq is supervised, set its priority higher
; so it starts first
priority=998
</pre>