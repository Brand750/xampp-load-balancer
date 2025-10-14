# Backend server configuration

Each backend is a full copy of XAMPP (`C:\xampp-server1`, `C:\xampp-server2`, `C:\xampp-server3`). Only these lines in each copy's `apache\conf\httpd.conf` differ from a stock install:

| Directive | server1 | server2 | server3 |
|---|---|---|---|
| `Define SRVROOT` / `ServerRoot` | `C:/xampp-server1/apache` | `C:/xampp-server2/apache` | `C:/xampp-server3/apache` |
| `Listen` | `8081` | `8082` | `8083` |
| `ServerName` | `localhost:8081` | `localhost:8082` | `localhost:8083` |
| `DocumentRoot` and its `<Directory>` | `C:/xampp-server1/htdocs` | `C:/xampp-server2/htdocs` | `C:/xampp-server3/htdocs` |
| `ScriptAlias /cgi-bin/` and its `<Directory>` | `C:/xampp-server1/cgi-bin/` | `C:/xampp-server2/cgi-bin/` | `C:/xampp-server3/cgi-bin/` |

`DirectoryIndex` is set to `index.html index.htm` so each server shows its own test page instead of XAMPP's dashboard redirect in `index.php`.

Each server's `htdocs\index.html` is replaced by the matching page in this folder, so you can see which backend answered.
