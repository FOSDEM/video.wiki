powerdns authorative server lua script round robin

https://doc.powerdns.com/authoritative/lua-records/


www    IN    LUA    A    "ifportup(443, {'192.0.2.1', '192.0.2.2'})"


www    IN    LUA    A    "ifportup(443, {'49.12.104.68','142.132.177.30'.'142.132.177.31','23.88.122.123'})"
www    IN    LUA    A    "ifportup(443, {'23.88.125.128', '142.132.177.43','23.88.118.126','142.132.177.16'})"
www    IN    LUA    A    "ifportup(443, {'78.47.67.129','142.132.177.47','142.132.177.18','142.132.177.46'})"
www    IN    LUA    A    "ifportup(443, {'142.132.177.20','142.132.177.48'.'88.99.80.133','88.198.156.213'})"


apt install pdns-server pdns-backend-sqlite3 sqlite3

https://doc.powerdns.com/authoritative/guides/basic-database.html

vi /etc/powerdns/pdns.conf

launch=gsqlite3
gsqlite3-database=/var/lib/powerdns/pdns.sqlite3
enabe-lua-records

sqlite3 /var/lib/powerdns/pdns.sqlite3 < /usr/share/doc/pdns-backend-sqlite3/schema.sqlite3.sql
chown -R pdns:pdns /var/lib/powerdns
systemctl restart pdns

pdnsutil create-zone fs.openfest.org ns1.fs.openfest.org
pdnsutil edit-zone fs.openfest.org