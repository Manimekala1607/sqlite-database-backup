# sqlite-database-backup
import sqlite3
import io
conn=sqlite3.connect('mydatabase.db')
with io.open('clients_dump.sql','w')as f:
    for linha in conn.iterdump():
        f.write('%s/n'%linha)
    print('Backup performed successfully')
    print('saved as mydatabase_dump.sql')
    conn.close()
OUTPUT:
Backup performed successfully
saved as mydatabase_dump.sql

