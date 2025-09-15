# User story 9: ORM
## Miêu tả
ORM là một kỹ thuật lập trình cho phép bạn làm việc với cơ sở dữ liệu quan hệ (như MySQL, PostgreSQL, SQL Server…) bằng cách sử dụng các đối tượng trong ngôn ngữ lập trình thay vì phải viết các câu lệnh SQL thủ công.

## Thực hiện
* Bước 1: key generate
php artisam key:generate

@nglthu ➜ /workspaces/myWebApp/QuanLyThuVien (main) $ php artisan key:generate
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through xdebug.client_host/xdebug.client_port).

   INFO  Application key set successfully.  
* Bước 2: migrate
php artisan migrate

@nglthu ➜ /workspaces/myWebApp/QuanLyThuVien (main) $ php artisan migrate
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through xdebug.client_host/xdebug.client_port).

   INFO  Running migrations.  

  2025_09_15_011318_create_books_table ................................................................................................. 6.74ms DONE

* Bước 3: db:seed
Dữ liệu trong databaseseeder

php artisan db:seed

@nglthu ➜ /workspaces/myWebApp/QuanLyThuVien (main) $ php artisan db:seed
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through xdebug.client_host/xdebug.client_port).

   INFO  Seeding database.  