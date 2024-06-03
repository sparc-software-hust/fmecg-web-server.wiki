Mỗi khi có trường mới update, việc thêm file migration sẽ không ảnh hưởng đến data và các trường hiện có. 
* Library: Sequelize
* Reference: [Sequelize Migrations](https://sequelize.org/docs/v6/other-topics/migrations/)

## 1. Giải thích flow
Flow migration chia làm 2 phần là schema migrations và data migrations (seed migrations). Sequelize có hỗ trợ chia làm 2 folder trong root directory:
- Folder `migrations`: chứa các file migrations được tạo từ command line (sẽ được trình bày ở dưới).
- Folder `seeders`: chứa các file dummy data được tạo từ command line.
Khi chạy các câu lệnh liên quan đến migrations, Sequelize sẽ lấy data từ 2 folder và đọc config từ file `.sequelizerc`.
Các câu lệnh để chạy migration đã được config trong `package.json` như dưới đây:
```
    "migrate": "npx sequelize-cli db:migrate --name",
    "migrate.all": "npx sequelize-cli db:migrate",
    "migration.create": "npx sequelize-cli migration:generate --name",
    "migration.rollback": "npx sequelize-cli db:migrate:undo --seed",
    "migration.rollback.all": "npx sequelize-cli db:migrate:undo:all",
    "seed": "npx sequelize-cli db:seed --seed",
    "seed.all": "npx sequelize-cli db:seed:all",
    "seed.create": "npx sequelize-cli seed:generate --name",
    "seed.rollback": "npx sequelize-cli db:seed:undo --seed",
    "seed.rollback.all": "npx sequelize-cli db:seed:undo:all"
``` 

## 2. Cách chạy migrations
#### 2.1. Schema migrations
- Tạo 1 file migration
```js
npm run migrate.create name-of-file
```
Khi đó Sequelize sẽ tạo cho chúng ta 1 file với format `timestamp-name-of-file.js`. Trong file sẽ có 2 hàm, `up` và `down`:
```js
```
