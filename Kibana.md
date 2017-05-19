wget https://artifacts.elastic.co/downloads/kibana/kibana-5.4.0-x86_64.rpm

systemctl daemon-reload
systemctl enable kibana.service
systemctl start kibana.service

/etc/kibana/kibana.yml